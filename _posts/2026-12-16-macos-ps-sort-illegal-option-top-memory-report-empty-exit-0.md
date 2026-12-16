---
title: "macOS ps: illegal option -- - for ps --sort=-rss — top-memory report is empty and exits 0"
description: >-
  macOS (BSD) ps has no --sort option. It prints "ps: illegal option -- -" and a usage
  text on stderr, but in `ps ... --sort=-rss | head` the pipeline carries on:
  a top-memory report prints a header and nothing else, exit 0. Use ps -m
  (sort by memory) or ps -r (sort by CPU), or sort the output yourself, and
  check for an empty result.
date: 2026-12-16
tags: [macos, ps, shell, bsd, monitoring]
---

A small script that reports the processes using the most memory, written with
`ps --sort=-rss`. On a Mac:

```console
$ env -i PATH=/usr/bin:/bin /bin/sh topmem.sh "$PIDS"; echo "exit $?"
ps: illegal option -- -
usage: ps [-AaCcEefhjlMmrSTvwXx] [-O fmt | -o fmt] [-G gid[,gid...]]
          [-g grp[,grp...]] [-u [uid,uid...]]
          [-p pid[,pid...]] [-t tty[,tty...]] [-U user[,user...]]
       ps [-L]
top memory:

exit 0
```

The error is on stderr, but the script does not stop. The report has a header
and an empty body, and the exit status is 0. For example, if a scheduled job writes this to a
log or sends it as a message, what you get is a daily "top memory:" with
nothing under it, which looks like a quiet machine.

macOS ships BSD `ps`, and its usage text lists only single-letter options.
There is no `--sort`, so the `--` is what it complains about. (I did not test
Linux for this post.)

## Reproduce

To keep the output reproducible (and not a list of whatever your Mac is
running), the scripts look at three dummy processes that we start ourselves.
Each one is a `perl` that allocates 300, 200 or 100 MB and sleeps:

```sh
T=$(mktemp -d)
cd "$T"
for n in 300 200 100; do
  perl -e '$x = "a" x ($ARGV[0] * 1024 * 1024); sleep 600' "$n" &
  echo $! >> pids
done
sleep 2
PIDS=$(paste -sd, pids)
echo "$PIDS"
```

```console
39472,39473,39474
```

(Your PIDs will differ. The `&` and `$!` are what let us stop exactly these
three at the end.) Save this as `topmem.sh`:

```sh
#!/bin/sh
# report the 3 processes using the most memory among the PIDs in $1
top=$(ps -p "$1" -o pid=,rss=,comm= --sort=-rss | head -3)
echo "top memory:"
echo "$top"
```

Run it with `env -i PATH=/usr/bin:/bin` so that no alias or other `ps` on your
PATH is involved (the output at the top). On its own, the command fails
properly:

```console
$ ps -p "$PIDS" -o pid=,rss=,comm= --sort=-rss; echo "exit $?"
ps: illegal option -- -
usage: ps [-AaCcEefhjlMmrSTvwXx] [-O fmt | -o fmt] [-G gid[,gid...]]
          [-g grp[,grp...]] [-u [uid,uid...]]
          [-p pid[,pid...]] [-t tty[,tty...]] [-U user[,user...]]
       ps [-L]
exit 1
```

The usual forms for "everything on the machine" fail the same way. The usage
text differs a little (`[-u]`) for `aux`:

```console
$ ps aux --sort=-%mem; echo "exit $?"
ps: illegal option -- -
usage: ps [-AaCcEefhjlMmrSTvwXx] [-O fmt | -o fmt] [-G gid[,gid...]]
          [-u]
          [-p pid[,pid...]] [-t tty[,tty...]] [-U user[,user...]]
       ps [-L]
exit 1
$ ps -eo pid,%mem --sort=-%mem; echo "exit $?"
ps: illegal option -- -
usage: ps [-AaCcEefhjlMmrSTvwXx] [-O fmt | -o fmt] [-G gid[,gid...]]
          [-g grp[,grp...]] [-u [uid,uid...]]
          [-p pid[,pid...]] [-t tty[,tty...]] [-U user[,user...]]
       ps [-L]
exit 1
```

The status is lost in the script because the pipeline's status is that of its
last command, `head`, which is happy with empty input. Running the script
under `sh -e`, under bash with only `-o pipefail`, and under bash with only
`-e` all give the same empty report and exit 0 (the usage text is the same as
above and left out here):

```console
$ env -i PATH=/usr/bin:/bin /bin/sh -e topmem.sh "$PIDS"; echo "exit $?"
top memory:

exit 0
$ env -i PATH=/usr/bin:/bin /bin/bash -o pipefail topmem.sh "$PIDS"; echo "exit $?"
top memory:

exit 0
$ env -i PATH=/usr/bin:/bin /bin/bash -e topmem.sh "$PIDS"; echo "exit $?"
top memory:

exit 0
```

Only bash with `-e` and `-o pipefail` together stops the script:

```console
$ env -i PATH=/usr/bin:/bin /bin/bash -e -o pipefail topmem.sh "$PIDS"; echo "exit $?"
ps: illegal option -- -
usage: ps [-AaCcEefhjlMmrSTvwXx] [-O fmt | -o fmt] [-G gid[,gid...]]
          [-g grp[,grp...]] [-u [uid,uid...]]
          [-p pid[,pid...]] [-t tty[,tty...]] [-U user[,user...]]
       ps [-L]
exit 1
```

## Fix

macOS `ps` can sort by itself, with two flags (from `man ps`):

- `-m` sorts by memory usage
- `-r` sorts by current CPU usage

A `=` after a keyword (`pid=`) leaves out its header, which is what you want
in a script. Save this as `topmem2.sh`, in the same folder:

```sh
#!/bin/sh
# report the 3 processes using the most memory among the PIDs in $1 (macOS)
top=$(ps -p "$1" -o pid=,rss=,comm= -m | head -3)
[ -n "$top" ] || { echo "ps returned nothing" >&2; exit 1; }
echo "top memory (pid, rss KB, command):"
echo "$top"
```

```console
$ env -i PATH=/usr/bin:/bin /bin/sh topmem2.sh "$PIDS"; echo "exit $?"
top memory (pid, rss KB, command):
39472 276384 perl
39473 175792 perl
39474  75104 perl
exit 0
```

(The RSS numbers move a little from run to run; in my run the order stayed.)

To look at every process, as `ps aux` does, use `-A` instead of `-p "$1"`.
So that this post does not list what runs on my Mac, I only checked the shape
of the result, with the three dummies still running:

```console
$ ps -A -o pid=,rss=,comm= -m | awk 'NR>1 && $2+0>prev {bad++} {prev=$2+0; n++} END {print "rows > 3: " (n>3 ? "yes" : "no"); print "rows out of order: " bad+0}'
rows > 3: yes
rows out of order: 0
$ ps -A -o pid=,rss=,comm= -m | awk 'NR==1{print "first row is the 300 MB dummy: " ($2>=250000 ? "yes" : "no")}'
first row is the 300 MB dummy: yes
```

`-r` is the CPU counterpart; I did not test it for ordering, because the
dummies are idle.

Two details:

- The `comm` column is last on purpose: if a command name ever contains spaces,
  a column after it would be hard to cut off. I did not test a name with spaces
  here (the dummies are all `perl`).
- The `[ -n "$top" ]` line is the guard. The exit status of the `ps | head`
  pipeline cannot be trusted, so test the result instead.

If you want to avoid ps's own sort flags, sort the output yourself. This is `ps -p` with a plain `sort`; the header line is dropped
with `awk 'NR>1'` so it cannot end up in the result:

```console
$ ps -p "$PIDS" -o pid,rss,comm | awk 'NR>1' | sort -k2 -nr | head -3
39472 276384 perl
39473 175792 perl
39474  75104 perl
```

(For all processes the same idea would be `ps -A -o pid,rss,comm`; I ran the
`sort` version here only with `-p`.)

## Clean up

Stop exactly the three dummies by their PIDs, and remove the folder:

```sh
kill $(cat pids)
cd /
rm -rf "$T"
```

## Checklist

- `ps --sort=...` does not exist in macOS `ps`. Use `ps -m` (memory) or `ps -r` (CPU),
  or `sort` the output (checked here with `-m` and with `sort`; `-r` not tested).
- Do not trust the status of `ps ... | head`. Check that the result is not
  empty.
- `-o pid=,rss=,comm=` gives header-less columns; put `comm` last.

Tested on macOS 26.5.2 (Apple silicon), `/bin/sh` and `/bin/bash` 3.2, BSD
`ps` from `/usr/bin`, `env -i PATH=/usr/bin:/bin`, 2026-12-16. Not tested: Linux,
other macOS versions.
