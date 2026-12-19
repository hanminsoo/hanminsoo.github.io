---
title: "macOS `sed: illegal option -- z` — joining lines into a comma list gives an empty `IN ()` and the script exits 0"
description: >-
  macOS sed has no -z (GNU's "separate lines by NUL" option), so the common
  one-liner `ids=$(sed -z 's/\n/,/g; s/,$//' ids.txt)` prints a usage message
  and leaves ids empty. A script that builds `WHERE id IN ($ids)` from it runs a
  valid statement that matches nothing, changes 0 rows and exits 0 (run with
  sh or bash; sh -e stops). The one-line `sed ':a;N;$!ba;s/\n/,/g'` fallback
  also fails on macOS, with "unused label" and unjoined output. Use `paste -sd,`
  and check the list before using it.
date: 2026-12-18
tags: [macos, sed, shell, bsd, sqlite]
---

A script that marks a list of job IDs as done, run on a Mac:

```console
$ sh mark.sh ids.txt; echo "exit $?"
sed: illegal option -- z
usage: sed script [-EHalnru] [-i extension] [file ...]
	sed [-EHalnu] [-i extension] [-e script] ... [-f script_file] ... [file ...]
marking: 
0
done
exit 0
```

"done", exit 0, and `SELECT changes()` printed `0`: nothing was marked. The
`marking:` line is empty because the list of IDs never got built. With stderr
discarded (a launchd job, cron), the only visible output is `marking:`, `0` and
`done`.

The script was written for Linux. By the GNU sed documentation (I did not test
this on Linux), `-z` separates lines by NUL instead of newline, so for a file
with no NUL bytes the whole file is one "line" and `s/\n/,/g` can join all of
it. macOS `sed` has no `-z`.

## Reproduce

```console
$ T=$(mktemp -d)
$ cd "$T"
$ printf '101\n102\n103\n' > ids.txt
$ sqlite3 jobs.db "create table jobs(id integer, done integer); insert into jobs values (101,0),(102,0),(103,0),(104,0);"
```

Save as `mark.sh`:

```sh
#!/bin/sh
# usage: mark.sh ids.txt
ids=$(sed -z 's/\n/,/g; s/,$//' "$1")
echo "marking: $ids"
sqlite3 jobs.db "UPDATE jobs SET done = 1 WHERE id IN ($ids); SELECT changes();"
echo "done"
```

The command on its own:

```console
$ sed -z 's/\n/,/g' ids.txt; echo "exit $?"
sed: illegal option -- z
usage: sed script [-EHalnru] [-i extension] [file ...]
	sed [-EHalnu] [-i extension] [-e script] ... [-f script_file] ... [file ...]
exit 1
```

Exit 1, so it does fail. But `ids=$(...)` captures only stdout, which is empty,
and the script goes on. `IN ()` is valid SQL for SQLite and matches no row, so
the database does not complain either:

```console
$ sqlite3 jobs.db "select * from jobs"
101|0
102|0
103|0
104|0
```

Whether the script stops depends on how it is run. Plain `sh` carries on, as
above, and so does `bash` (here `/bin/bash` 3.2.57):

```console
$ bash mark.sh ids.txt 2>&1 | tail -3
marking: 
0
done
```

With `-e`, a failing assignment from `$(...)` ends the script:

```console
$ sh -e mark.sh ids.txt; echo "sh -e exit $?"
sed: illegal option -- z
usage: sed script [-EHalnru] [-i extension] [file ...]
	sed [-EHalnu] [-i extension] [-e script] ... [-f script_file] ... [file ...]
sh -e exit 1
```

The options this `sed` lists in its usage line are `-E -H -a -i -l -n -r -u`
(plus `-e`, `-f`, `-I` in the man page). There is no `-z`, and no `-s` either
(`-s`, treat files separately, is also a GNU option, per its documentation;
`sed -s -n 1p a b` gives the same "illegal option" here).

## The other Linux answer fails too

The old way to join lines without `-z` is a loop with a label:

```console
$ sed ':a;N;$!ba;s/\n/,/g' ids.txt; echo "exit $?"
sed: 2: ":a;N;$!ba;s/\n/,/g
": unused label 'a;N;$!ba;s/\n/,/g'
101
102
103
exit 0
```

Going by the error message, this `sed` reads the label as everything after the
`:` (`a;N;$!ba;s/\n/,/g`), so there is no loop. It complains, but it still
prints the file unchanged and exits 0 here; I did not find out why it exits 0
after an "unused label" error. Splitting it into separate `-e` pieces works:

```console
$ sed -e ':a' -e 'N' -e '$!ba' -e 's/\n/,/g' ids.txt
101,102,103
```

It works, but it is hard to read.

## Fix

For "join lines with a comma", `paste -sd,` is in the system and is the
shortest:

```console
$ paste -sd, ids.txt
101,102,103
```

An empty file gives an empty string (shown below, not an error), so check the result before using it. The
script, rewritten (`mark2.sh`):

```sh
#!/bin/sh
# usage: mark2.sh ids.txt
ids=$(paste -sd, "$1") || exit 1
case $ids in
  ''|*[!0-9,]*) echo "bad id list: '$ids'" >&2; exit 1 ;;
esac
echo "marking: $ids"
sqlite3 jobs.db "UPDATE jobs SET done = 1 WHERE id IN ($ids); SELECT changes();" || exit 1
echo "done"
```

```console
$ sh mark2.sh ids.txt; echo "exit $?"
marking: 101,102,103
3
done
exit 0
$ sqlite3 jobs.db "select * from jobs"
101|1
102|1
103|1
104|0
$ : > empty.txt
$ sh mark2.sh empty.txt; echo "exit $?"
bad id list: ''
exit 1
$ printf 'a b\n"x"\n' > odd.txt
$ sh mark2.sh odd.txt; echo "exit $?"
bad id list: 'a b,"x"'
exit 1
```

The `case` check does two jobs: an empty list stops the script instead of
running `IN ()`, and anything that is not digits and commas is refused before it
reaches the SQL text. Building SQL by pasting text together is only safe for a
list you have checked like this.

Other ways to join, all in the system:

```console
$ tr '\n' ',' < ids.txt | sed 's/,$//'
101,102,103
$ awk 'NR>1 {printf ","} {printf "%s", $0} END {print ""}' ids.txt
101,102,103
$ perl -0pe 's/\n(?=.)/,/g; s/\n$//' ids.txt
101,102,103
```

(Here `tr` and `perl` printed no final newline, and `paste` and `awk` did;
`$(...)` strips it either way.)

## Checklist

- `grep -rnE 'sed -[zs]' scripts/` — `-z` and `-s` are not accepted by this Mac's sed.
- Joining lines: `paste -sd, FILE`. Not `sed -z`, and not the one-line
  `sed ':a;N;$!ba;...'` form.
- After any `x=$(cmd)` that feeds a query, a path or a `rm`: `[ -n "$x" ]` or a
  `case` that refuses the empty value. `IN ()` is valid SQL and does not fail.
- Do not let stderr go to /dev/null for the first run on a new machine.

Tested on macOS 26.5.2 (Apple silicon), `/usr/bin/sed`, `/usr/bin/paste`,
`/bin/sh` and `/bin/bash` 3.2.57, SQLite from `/usr/bin/sqlite3`, 2026-12-20.
Not tested: GNU sed (`-z` behavior is from its documentation), Linux, other
macOS versions.
