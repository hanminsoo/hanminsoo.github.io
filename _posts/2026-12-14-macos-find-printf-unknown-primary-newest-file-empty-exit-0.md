---
title: "macOS find: -printf: unknown primary or operator — newest-file script prints an empty name and exits 0"
description: >-
  macOS (BSD) find has no -printf. It does say so on stderr, but when find is
  the first stage of a pipeline the script goes on: `find -printf | sort |
  tail -1` produces an empty string, the script prints "newest: " and exits
  0, even with pipefail. Use find -exec stat -f '%m %N' {} + for sizes and
  times, -exec basename {} \; for names, and check for an empty result.
date: 2026-12-14
tags: [macos, find, shell, bsd, stat]
---

A backup script that picks the newest file in a folder. It works on a Linux
box. On a Mac:

```console
$ ./newest.sh backups; echo "exit $?"
find: -printf: unknown primary or operator
newest: 
exit 0
```

The error is there on stderr, but the script does not stop. `newest` is empty,
the next line prints an empty name, and the exit status is 0. In a cron or
launchd job, stderr usually goes to a log nobody reads, so what you see is a
backup that "succeeded" and copied nothing, or a `cp ""` that fails later
with a confusing message.

`-printf` is a GNU find (Linux) feature. macOS ships BSD find, which does not
have it.

## Reproduce

Everything below was run with `/usr/bin/find`. (If `find` is a shell function
or an alias on your Mac, `command -v find` shows it; the error text differs
for a different find.)

```console
$ T=$(mktemp -d)
$ cd "$T"
$ mkdir backups
$ for i in 1 2 3; do echo $i > backups/db-$i.sql; touch -t 20261201000$i backups/db-$i.sql; done
```

Save this as `newest.sh`:

```sh
#!/bin/sh
# print the newest file in a folder
dir=${1:?usage: newest.sh DIR}
newest=$(find "$dir" -type f -printf '%T@ %p\n' | sort -n | tail -1 | cut -d' ' -f2-)
echo "newest: $newest"
```

```console
$ env -i PATH=/usr/bin:/bin /bin/sh newest.sh backups; echo "exit $?"
find: -printf: unknown primary or operator
newest: 
exit 0
```

Why the exit status is 0: the status of a pipeline is that of its last
command, here `cut`, which is happy to print nothing for empty input. Running
the script as `/bin/bash -o pipefail newest.sh backups` (bash 3.2) printed the
same "newest: " and exit 0: the script's last command is `echo`, and nothing
looks at the status of the assignment before it.

`set -e` alone does not help either, and neither does `pipefail` alone. Only
bash with both together stops the script:

```console
$ env -i PATH=/usr/bin:/bin /bin/sh -e newest.sh backups; echo "exit $?"
find: -printf: unknown primary or operator
newest: 
exit 0
$ env -i PATH=/usr/bin:/bin /bin/bash -e newest.sh backups; echo "exit $?"
find: -printf: unknown primary or operator
newest: 
exit 0
$ env -i PATH=/usr/bin:/bin /bin/bash -e -o pipefail newest.sh backups; echo "exit $?"
find: -printf: unknown primary or operator
exit 1
```

The find error itself is a hard failure when it is the whole command:

```console
$ /usr/bin/find backups -type f -printf '%f\n'; echo "exit $?"
find: -printf: unknown primary or operator
exit 1
```

So the trap is the pipeline, not find: once something is after a `|`, the
exit 1 is gone.

## Fix

`-printf` is mostly used for three things. BSD replacements:

| GNU find | macOS |
|---|---|
| `-printf '%T@ %p\n'` (mtime, path) | `-exec stat -f '%m %N' {} +` |
| `-printf '%s %p\n'` (size, path) | `-exec stat -f '%z %N' {} +` |
| `-printf '%f\n'` (file name only) | `-exec basename {} \;` |

`stat -f` is the BSD stat format; `%m` is the modification time in seconds
since the epoch, `%N` the name, `%z` the size in bytes.

Save this as `newest2.sh`. It also refuses an empty result, which is the part
that turns this from a silent failure into an error:

```sh
#!/bin/sh
dir=${1:?usage: newest2.sh DIR}
newest=$(find "$dir" -type f -exec stat -f '%m %N' {} + | sort -n | tail -1 | cut -d' ' -f2-)
[ -n "$newest" ] || { echo "no files in $dir" >&2; exit 1; }
echo "newest: $newest"
```

```console
$ env -i PATH=/usr/bin:/bin /bin/sh newest2.sh backups; echo "exit $?"
newest: backups/db-3.sql
exit 0
$ mkdir empty
$ env -i PATH=/usr/bin:/bin /bin/sh newest2.sh empty; echo "exit $?"
no files in empty
exit 1
$ env -i PATH=/usr/bin:/bin /bin/sh newest2.sh /nonexist; echo "exit $?"
find: /nonexist: No such file or directory
no files in /nonexist
exit 1
```

A name with a space survives, because only the first space (after the
number) is a separator in `cut -d' ' -f2-`:

```console
$ touch "backups/a b.sql"; touch -t 202612100000 "backups/a b.sql"
$ env -i PATH=/usr/bin:/bin /bin/sh newest2.sh backups
newest: backups/a b.sql
```

File names and sizes:

```console
$ /usr/bin/find backups -type f -exec basename {} \; | sort
a b.sql
db-1.sql
db-2.sql
db-3.sql
$ /usr/bin/find backups -name 'db-1.sql' -exec stat -f '%z %N' {} +
2 backups/db-1.sql
```

A file name containing a newline would break the line-based `sort` and `cut`;
I did not test that case.

Clean up:

```console
$ cd /
$ rm -r "${T:?}"
```

## Checklist

- macOS find has no `-printf`. Alone it exits 1; in front of a `|` the script
  carries on with an empty value and exits 0, with `-e` alone or `pipefail`
  alone; only bash with `set -eo pipefail` together stops it.
- Look for it: `grep -n -e '-printf' script.sh`.
- mtime/size: `-exec stat -f '%m %N' {} +`, `'%z %N'`. Names:
  `-exec basename {} \;`.
- After `$(...)`, test `[ -n "$x" ]` and exit 1 with a message. That is the
  check that catches this whatever the cause.
- `-maxdepth` and `-mindepth` do work on macOS find.
- In cron/launchd, send stderr to a log you read.

Tested on macOS 26.5.2 (Apple silicon), /bin/sh and /bin/bash 3.2, BSD find
and stat from /usr/bin, `env -i PATH=/usr/bin:/bin`. Not tested: GNU find on
Linux (the `-printf` behavior comes from its manual), other macOS versions.
