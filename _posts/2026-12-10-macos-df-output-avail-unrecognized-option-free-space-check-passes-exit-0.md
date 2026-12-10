---
title: "macOS `df: unrecognized option --output=avail` — a free-space check prints \"ok:  KB free\" and exits 0"
description: >-
  macOS df has no --output and no -B: `df --output=avail DIR` and `df -BG`
  exit 64 with a usage message. In a script, `avail=$(df --output=avail "$1" |
  tail -n 1)` is empty, `[ "$avail" -lt 5000000 ]` prints "integer expression
  expected" and the check passes with exit 0 under sh and bash, while zsh
  reads the empty value as 0 and refuses. Use `df -Pk DIR | awk 'NR==2 {print
  $4}'`, and check that the result is a number.
date: 2026-12-10
tags: [macos, df, shell, bsd, posix]
---

A guard that should stop a download unless the folder has 5 GB free, run on a
Mac:

```console
$ ./check-space.sh .; echo "exit $?"
df: unrecognized option `--output=avail'
usage: df [--libxo] [-b | -g | -H | -h | -k | -m | -P] [-acIilnY] [-,] [-T type] [-t type]
          [file | filesystem ...]
./check-space.sh: line 4: [: : integer expression expected
ok:  KB free
exit 0
```

Three lines of complaint, then "ok" and exit 0. With stderr thrown away (a
launchd job, a cron mail you never read), only the "ok" is left:

```console
$ ./check-space.sh . 2>/dev/null; echo "exit $?"
ok:  KB free
exit 0
```

The script was written on Linux, where GNU `df` has `--output`. macOS `df`
doesn't, so the "free space" is an empty string and the comparison that
should have stopped the job fails open.

## Reproduce

In a scratch folder:

```console
$ T=$(mktemp -d)
$ cd "$T"
```

Save this as `check-space.sh` and `chmod +x` it:

```sh
#!/bin/sh
# check-space.sh DIR — stop unless DIR has 5 GB free
avail=$(df --output=avail "$1" | tail -n 1)
if [ "$avail" -lt 5000000 ]; then
  echo "not enough space: $avail KB" >&2
  exit 1
fi
echo "ok: $avail KB free"
```

The two options people reach for both fail the same way, exit 64:

```console
$ df --output=avail .; echo "exit $?"
df: unrecognized option `--output=avail'
usage: df [--libxo] [-b | -g | -H | -h | -k | -m | -P] [-acIilnY] [-,] [-T type] [-t type]
          [file | filesystem ...]
exit 64
$ df -BG .; echo "exit $?"
df: invalid option -- B
usage: df [--libxo] [-b | -g | -H | -h | -k | -m | -P] [-acIilnY] [-,] [-T type] [-t type]
          [file | filesystem ...]
exit 64
```

The usage message goes to stderr, so `$(...)` captures nothing and `tail -n 1`
of nothing is nothing. The exit status of the pipeline is `tail`'s (0), not
`df`'s (64).

## Why "ok" and not an error — it depends on the shell

`[ "" -lt 5000000 ]` is not a number comparison, it is an error, and what a
script does with it depends on the shell. The same file, run three ways (only the
last two lines of each):

```console
$ sh check-space.sh . 2>&1 | tail -2; bash check-space.sh . 2>&1 | tail -2; zsh check-space.sh . 2>&1 | tail -2
check-space.sh: line 4: [: : integer expression expected
ok:  KB free
check-space.sh: line 4: [: : integer expression expected
ok:  KB free
          [file | filesystem ...]
not enough space:  KB
```

- `sh` and `bash` (3.2.57 here): `[` returns 2 (`[ "" -lt 5000000 ]; echo $?`
  prints `[: : integer expression expected` and then `2` in both), the `if` takes the `else` path,
  the job goes ahead with no space check. Exit 0.
- `zsh` (5.9): the empty string is read as 0, so the check refuses — by
  accident, with a message that shows nothing was measured. Exit 1.

So a script that worked while you tried it by hand in zsh can start a download
from launchd under `/bin/sh`. Same file, opposite result.

## Fix: `df -Pk`, and refuse anything that is not a number

`-P` (POSIX output, one line per filesystem) and `-k` (1024-byte blocks) are
in both macOS and GNU `df`. The fourth column is the free space:

```console
$ df -k .
Filesystem   1024-blocks      Used Available Capacity iused     ifree %iused  Mounted on
/dev/disk3s5   239362496 176453696  24404392    88% 5774187 244043920    2%   /System/Volumes/Data
$ df -Pk .
Filesystem   1024-blocks      Used Available Capacity  Mounted on
/dev/disk3s5   239362496 176453696  24404392    88%    /System/Volumes/Data
```

Without `-P` macOS adds the inode columns (as above). `-P` gives the fixed
POSIX layout, so take the value with awk. Save this as `free-kb.sh`:

```sh
# free_kb PATH — print free 1K blocks, return 1 if it can't tell
free_kb() {
  out=$(df -Pk "$1" 2>/dev/null) || return 1
  kb=$(printf '%s\n' "$out" | awk 'NR==2 {print $4}')
  case $kb in ''|*[!0-9]*) return 1 ;; esac
  printf '%s\n' "$kb"
}
```

`out=$(df ...) || return 1` keeps `df`'s own failure (a path that does not
exist exits 1) from being hidden behind a pipe, and the `case` rejects an empty
or non-numeric answer before any `[ -lt ]` sees it. And the guard, saved as
`check-space2.sh`:

```sh
#!/bin/sh
# check-space2.sh DIR — stop unless DIR has 5 GB free
. ./free-kb.sh
dir=${1:?usage: check-space2.sh DIR}
kb=$(free_kb "$dir") || { echo "cannot read free space of $dir" >&2; exit 2; }
if [ "$kb" -lt 5000000 ]; then
  echo "not enough space: $kb KB" >&2
  exit 1
fi
echo "ok: $kb KB free"
```

```console
$ chmod +x check-space2.sh
$ ./check-space2.sh .; echo "exit $?"
ok: 24404392 KB free
exit 0
$ ./check-space2.sh /nonexistent; echo "exit $?"
cannot read free space of /nonexistent
exit 2
$ ./check-space2.sh; echo "exit $?"
./check-space2.sh: line 4: 1: usage: check-space2.sh DIR
exit 1
```

Missing path, no argument and "could not measure" now all stop the job; only a
number reaches the comparison. The free-space numbers differ from one command to the next (the volume is in
use: 24404392 KB above, 24404384 KB a moment later); they are the real output of
each run, not a fixed value. (`df -Pk /nonexistent` itself prints
`df: /nonexistent: No such file or directory` and exits 1.)

## Two other things in the macOS `df` output

- **`df -k /` shows a small "Used".** On APFS the system volume `/` and the
  data volume share one container. In my run `/` showed 16 GB used and the data
  volume 176 GB, with the same Available (24404304 KB at that moment) on both lines. In
  my run only Available was the number to trust; ask about the folder you will
  write to (`df -Pk "$dir"`) and read that column.
- **Human-readable sizes** are `df -h` (powers of 1024, `228Gi`) and `df -g`
  (whole GB, rounded down: 23 for about 24.4 million KB). For a threshold, compare the
  KB number instead of the rounded one.

## Checklist

- `df --output=...`, `df -B...`: GNU only. On macOS they exit 64 with a usage
  message on stderr.
- `$(df ... | tail -n 1)` hides the failure: the pipeline exit is `tail`'s.
- An empty value in `[ "$x" -lt N ]` is an error whose effect depends on the
  shell: `sh`/`bash` pass the check, `zsh` reads it as 0.
- Portable: `df -Pk DIR`, fourth field, then `case $kb in ''|*[!0-9]*)` to
  refuse a non-number.
- Check the *folder you write to*, not `/`.

Tested on macOS 26.5.2 (Apple silicon), `/bin/sh` and bash 3.2.57, zsh 5.9, df
from the system (shell_cmds / file_cmds, no Homebrew coreutils), APFS. Not
tested: GNU df (Linux or Homebrew `gdf`), Intel Macs, network or exFAT volumes.
