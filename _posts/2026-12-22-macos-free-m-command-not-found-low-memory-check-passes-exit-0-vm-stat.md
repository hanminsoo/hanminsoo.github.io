---
title: "macOS `free: command not found` (`free -m`) — a low-memory check prints \"ok\" and exits 0 (use vm_stat)"
description: >-
  macOS has no `free` command. In a script, `avail=$(free -m | awk '/^Mem:/
  {print $7}')` is empty, `[ "$avail" -lt 1000 ]` prints "integer expression
  expected", and the low-memory check passes with "ok" and exit 0 under sh and
  bash 3.2, while zsh reads the empty value as 0 and says "low memory". Read
  `vm_stat`, take the page size from its first line, and refuse to continue
  when the result is not a number.
date: 2026-12-22
tags: [macos, free, vm_stat, memory, shell, bsd, posix]
---

A script that warns before a big job when the machine is short of memory, run
on a Mac:

```console
$ ./lowmem-check.sh; echo "exit $?"
./lowmem-check.sh: line 3: free: command not found
available:  MB
./lowmem-check.sh: line 5: [: : integer expression expected
ok
exit 0
```

"available:  MB" is blank, and the script says `ok` and exits 0. If the two
error lines go to a log nobody reads (launchd, cron, `2>/dev/null`), all that
is left is:

```console
$ ./lowmem-check.sh 2>/dev/null; echo "exit $?"
available:  MB
ok
exit 0
```

A guard that always says "ok" is worse than no guard. And it is not the same
in every shell, which makes it harder to notice (below).

## Reproduce

In a scratch folder, save this as `lowmem-check.sh` and `chmod +x` it:

```sh
#!/bin/sh
# lowmem-check.sh — warn when less than 1000 MB is available
avail=$(free -m | awk '/^Mem:/ {print $7}')
echo "available: ${avail} MB"
if [ "$avail" -lt 1000 ]; then
  echo "low memory" >&2
  exit 1
fi
echo "ok"
```

`free` is a procps (Linux) tool; in recent procps, `free -m` prints a table in
megabytes whose `Mem:` row has "available" in column 7 (older versions have no
such column). (I did not run it on Linux.) macOS
does not ship it:

```console
$ free -m; echo "exit $?"
command not found: free
exit 127
$ free -m | awk '/^Mem:/ {print $7}'; echo "exit ${pipestatus[*]}"
command not found: free
exit 127 0
```

(The `${pipestatus[*]}` line is zsh: the pipeline's last command, `awk`,
succeeded, so a pipeline without `pipefail` reports 0.) The `$(...)` therefore
captures an empty string, and what happens next depends on the shell.

## Same script, three answers

```console
$ for s in sh bash zsh; do echo "-- $s"; $s lowmem-check.sh; echo "exit $?"; done
-- sh
lowmem-check.sh: line 3: free: command not found
available:  MB
lowmem-check.sh: line 5: [: : integer expression expected
ok
exit 0
-- bash
lowmem-check.sh: line 3: free: command not found
available:  MB
lowmem-check.sh: line 5: [: : integer expression expected
ok
exit 0
-- zsh
lowmem-check.sh:3: command not found: free
available:  MB
low memory
exit 1
```

`/bin/sh` here is bash 3.2 in POSIX mode:

```console
$ /bin/sh --version | head -1
GNU bash, version 3.2.57(1)-release (arm64-apple-darwin25)
$ sh -c '[ "" -lt 1000 ]; echo $?'
sh: line 0: [: : integer expression expected
2
$ bash -c '[ "" -lt 1000 ]; echo $?'
bash: line 0: [: : integer expression expected
2
$ zsh -c '[ "" -lt 1000 ]; echo $?'
0
```

In `sh` and `bash`, `[ "" -lt 1000 ]`
is an error with status 2, and an `if` treats any non-zero status as "false",
so the script falls through to `ok`. zsh's `[` evaluates the empty string as
0, `0 -lt 1000` is true, and it says "low memory" without any message about
why. That is also a wrong answer; it just happens to be the cautious one.

`set -e` does not save you, because the failing command is inside `$(...)`
in a plain assignment *of a pipeline*, and only the last command's status (awk,
0) counts:

```console
$ sh -e lowmem-check.sh; echo "exit $?"
lowmem-check.sh: line 3: free: command not found
available:  MB
lowmem-check.sh: line 5: [: : integer expression expected
ok
exit 0
$ bash -e -o pipefail lowmem-check.sh; echo "exit $?"
lowmem-check.sh: line 3: free: command not found
exit 127
```

In my tests `sh -e` did not stop it, and `bash -e -o pipefail` stopped it with
127. I did not try other combinations.

## Fix: read `vm_stat`, take the page size from it, check the number

macOS reports memory in pages, and the page size is on the first line of
`vm_stat` (16384 bytes on this Apple silicon Mac; 4096 is what I would expect on
Intel, but I did not test one):

```console
$ vm_stat | head -4
Mach Virtual Memory Statistics: (page size of 16384 bytes)
Pages free:                                     7800.
Pages active:                                 162454.
Pages inactive:                               154970.
```

There is no `available` row. For the check I add `free + inactive +
speculative` pages. That is my own approximation of "memory that could be
handed out without swapping", not an official number, and it will differ from
what Activity Monitor shows. Pick a threshold by looking at what it says on
your machine in normal use.

Save this as `lowmem-check2.sh`:

```sh
#!/bin/sh
# lowmem-check2.sh — warn when less than N MB is reclaimable (default 1000)
min=${1:-1000}
out=$(vm_stat) || { echo "vm_stat failed" >&2; exit 2; }
avail=$(printf '%s\n' "$out" | awk '
  /page size of/            { ps = $8 }
  /^Pages free:/            { n += $3 }
  /^Pages inactive:/        { n += $3 }
  /^Pages speculative:/     { n += $3 }
  END { if (ps > 0) printf "%d", n * ps / 1048576 }')
case $avail in ''|*[!0-9]*) echo "cannot read memory: '$avail'" >&2; exit 2 ;; esac
echo "available: $avail MB (free + inactive + speculative)"
if [ "$avail" -lt "$min" ]; then
  echo "low memory" >&2
  exit 1
fi
echo "ok"
```

```console
$ chmod +x lowmem-check2.sh
$ ./lowmem-check2.sh; echo "exit $?"
available: 2753 MB (free + inactive + speculative)
ok
exit 0
$ for s in sh bash zsh; do $s lowmem-check2.sh 100000; echo "exit $?"; done
available: 2754 MB (free + inactive + speculative)
low memory
exit 1
available: 2755 MB (free + inactive + speculative)
low memory
exit 1
available: 2755 MB (free + inactive + speculative)
low memory
exit 1
```

The first run uses the 1000 MB default; the loop passes an impossible 100000
MB limit to see the failure path, and all three shells agree. (The number moves
a little between runs; memory is live.) This Mac has 8 GB.

The third state, "cannot tell", is a separate exit code (2) rather than an
accidental ok. To see it I put a stand-in `vm_stat` first in `PATH`, once
printing `garbage` and once exiting 1:

```console
$ mkdir fake
$ printf '#!/bin/sh\necho garbage\n' > fake/vm_stat; chmod +x fake/vm_stat
$ PATH="$PWD/fake:$PATH" ./lowmem-check2.sh; echo "exit $?"
cannot read memory: ''
exit 2
$ printf '#!/bin/sh\nexit 1\n' > fake/vm_stat
$ PATH="$PWD/fake:$PATH" ./lowmem-check2.sh; echo "exit $?"
vm_stat failed
exit 2
$ rm -r fake
```

These stand-ins are mine, not real `vm_stat` output; they only show that the
script stops with 2 instead of doing arithmetic on nothing.

## If you only want a quick look

```console
$ memory_pressure | tail -1
System-wide memory free percentage: 69%
$ /usr/sbin/sysctl -n hw.memsize
8589934592
```

`memory_pressure` prints many lines and the last one is the percentage; that
is a different measure from the one above (69% here, where my sum is about a
third of 8 GB), so do not mix thresholds between them. `sysctl` lives in
`/usr/sbin`, which is normally on `PATH` in a Terminal login shell but was not on
the `PATH` of the shell I used (`command not found: sysctl`), hence the full
path.

## Checklist

- `free` does not exist on macOS: `command not found`, exit 127. `free -m |
  awk ...` inside `$(...)` gives an empty string and a pipeline status of 0.
- Empty value in `[ "$x" -lt N ]`: sh and bash 3.2 print "integer expression
  expected" and the `if` is false (so "ok"); zsh treats it as 0 (so "low
  memory"). Neither is a real answer.
- macOS: `vm_stat` pages times the page size from its first line; there is no
  "available" row, so define your own sum and say so.
- Check the number with `case $x in ''|*[!0-9]*)` and give "cannot tell" its
  own exit code.
- Do not put `free` on a launchd or cron job without looking at stderr at least
  once.

Tested on macOS 26.5.2 (Apple silicon, 8 GB), `/bin/sh`, bash 3.2.57 and zsh
5.9, system `vm_stat`, `memory_pressure`, `awk`. Not tested: Linux `free`
(output format taken from its documentation), Intel Macs (page size 4096
assumed), Homebrew `procps`.
