---
title: "macOS `getopt --long` doesn't work: the options become file names and the script exits 0"
description: >-
  The Linux idiom `OPTS=$(getopt -o vo: --long verbose,output: -- "$@") ||
  exit 1; eval set -- "$OPTS"` runs on macOS without an error: macOS getopt
  (BSD) takes `-o` as the option string, stops at `vo:`, and returns
  everything after it as operands, exit 0. The script sees verbose=0, the
  default output file, and "vo:", "--long", "-v", "--output" as file names.
  `getopt -T` exits 0 here (GNU getopt exits 4, per the util-linux docs). Called the BSD way,
  `--output` gives "getopt: illegal option -- -", and arguments with spaces
  are split. Fixes: the shell's built-in `getopts` for short options, a
  plain `while`/`case` loop for long ones, or check `getopt -T` for 4
  before relying on GNU getopt.
tags: [macos, getopt, getopts, bash, shell, bsd]
---

A script with Linux-style option parsing, run on a Mac:

```console
$ ./opts-linux.sh -v --output result.txt a.log; echo "exit $?"
verbose=0 out=report.txt
file: vo:
file: --long
file: verbose,output:
file: -n
file: opts-linux.sh
file: --
file: -v
file: --output
file: result.txt
file: a.log
exit 0
```

No error, exit 0. But `-v` was not seen, the output went to the default
`report.txt` instead of `result.txt`, and the script's own getopt settings
(`vo:`, `--long`, ...) arrived as file names. A script that loops over
those "files" — copies them, deletes them, uploads them — does that to the
wrong list, and nothing tells you.

## Reproduce

In a scratch folder:

```console
$ T=$(mktemp -d)
$ cd "$T"
```

Save this as `opts-linux.sh` — the usual way to parse short and long
options with GNU getopt (util-linux):

```bash
#!/bin/bash
# Parse -v/--verbose and -o/--output FILE, the usual GNU getopt way.
OPTS=$(getopt -o vo: --long verbose,output: -n opts-linux.sh -- "$@") || exit 1
eval set -- "$OPTS"
verbose=0
out=report.txt
while true; do
  case "$1" in
    -v|--verbose) verbose=1; shift ;;
    -o|--output) out=$2; shift 2 ;;
    --) shift; break ;;
    *) echo "internal error: $1" >&2; exit 1 ;;
  esac
done
echo "verbose=$verbose out=$out"
for f in "$@"; do echo "file: $f"; done
```

```console
$ chmod +x opts-linux.sh
$ ./opts-linux.sh -v --output result.txt a.log; echo "exit $?"
verbose=0 out=report.txt
file: vo:
file: --long
file: verbose,output:
file: -n
file: opts-linux.sh
file: --
file: -v
file: --output
file: result.txt
file: a.log
exit 0
```

## What macOS getopt did

`/usr/bin/getopt` on macOS is the BSD one. Its whole syntax is
`getopt optstring [args ...]`: the **first** argument is the option string,
and there are no `-o`, `--long`, `-n` or `-T` options. Run the script's
getopt line by hand:

```console
$ getopt -o vo: --long verbose,output: -n opts-linux.sh -- -v --output result.txt a.log; echo "exit $?"
 -- vo: --long verbose,output: -n opts-linux.sh -- -v --output result.txt a.log
exit 0
```

- `-o` became the option string.
- `vo:` does not start with `-`, so getopt took it as the first operand and
  stopped parsing there.
- It printed ` --` and then every remaining argument, unchanged, and
  exited 0.

So `|| exit 1` never fires. `eval set -- "$OPTS"` makes `--` the first
argument; the `while` loop's `--) shift; break` ends at once, and everything
after it is treated as file names. The script's own `-v` and `--output` are
in that list too.

`set -e` does not help either — there is no failing command:

```console
$ bash -ec './opts-linux.sh -v; echo "still ran"'
verbose=0 out=report.txt
file: vo:
file: --long
file: verbose,output:
file: -n
file: opts-linux.sh
file: --
file: -v
still ran
```

The test that some scripts use to check for GNU getopt also passes quietly
here. GNU getopt's `-T` exits 4 (per the util-linux man page; not tested
here). On macOS:

```console
$ getopt -T; echo "exit $?"
 --
exit 0
$ getopt --test; echo "exit $?"
 --
exit 0
```

Called the BSD way, with the option string first, short options work and
long ones do not:

```console
$ getopt vo: -v -o result.txt a.log; echo "exit $?"
 -v -o result.txt -- a.log
exit 0
$ getopt vo: -v --output result.txt a.log; echo "exit $?"
getopt: illegal option -- -
 -v -o utput -- result.txt a.log
exit 1
```

`--output` was read as `-` (illegal) and then `-o` with the value `utput`.

And arguments with spaces don't survive. The man page says so under BUGS
("Arguments containing white space or embedded shell metacharacters
generally will not survive intact"):

```console
$ getopt vo: -v -o "my file.txt" a.log
 -v -o my file.txt -- a.log
$ bash -c 'set -- $(getopt vo: -v -o "my file.txt" a.log); printf "[%s]\n" "$@"'
[-v]
[-o]
[my]
[file.txt]
[--]
[a.log]
```

So on macOS, `/usr/bin/getopt` is not worth using even for short options.

## Fix 1: short options only — the shell's `getopts`

`getopts` (with an **s**) is a shell builtin, specified by POSIX. It
handles grouped options (`-vo FILE`, `-vofile.txt`) and values with spaces.
It has no long options. On this Mac, `/bin/sh`, `/bin/bash` and `/bin/zsh`
all have it and parse the same way:

```console
$ for sh in /bin/sh /bin/bash /bin/zsh; do $sh -c 'set -- -vofile.txt a.log; while getopts vo: o; do echo "opt=$o arg=${OPTARG-}"; done; shift $((OPTIND-1)); echo "rest: $*"'; done
opt=v arg=
opt=o arg=file.txt
rest: a.log
opt=v arg=
opt=o arg=file.txt
rest: a.log
opt=v arg=
opt=o arg=file.txt
rest: a.log
```

Save this as `opts-short.sh`:

```bash
#!/bin/bash
# Short options only, with the shell's built-in getopts.
verbose=0
out=report.txt
while getopts 'vo:' opt; do
  case $opt in
    v) verbose=1 ;;
    o) out=$OPTARG ;;
    *) echo "usage: $0 [-v] [-o FILE] [file ...]" >&2; exit 1 ;;
  esac
done
shift $((OPTIND - 1))
echo "verbose=$verbose out=$out"
for f in "$@"; do echo "file: $f"; done
```

```console
$ chmod +x opts-short.sh
$ ./opts-short.sh -v -o result.txt a.log; echo "exit $?"
verbose=1 out=result.txt
file: a.log
exit 0
$ ./opts-short.sh -vo "my result.txt" a.log "b c.log"; echo "exit $?"
verbose=1 out=my result.txt
file: a.log
file: b c.log
exit 0
$ ./opts-short.sh -oresult.txt a.log; echo "exit $?"
verbose=0 out=result.txt
file: a.log
exit 0
$ ./opts-short.sh -x a.log; echo "exit $?"
./opts-short.sh: illegal option -- x
usage: ./opts-short.sh [-v] [-o FILE] [file ...]
exit 1
$ ./opts-short.sh -o; echo "exit $?"
./opts-short.sh: option requires an argument -- o
usage: ./opts-short.sh [-v] [-o FILE] [file ...]
exit 1
```

A long option is refused, not silently misread:

```console
$ ./opts-short.sh --output result.txt a.log; echo "exit $?"
./opts-short.sh: illegal option -- -
usage: ./opts-short.sh [-v] [-o FILE] [file ...]
exit 1
```

## Fix 2: long options too — a plain `while`/`case` loop

No external tool at all. Save this as `opts.sh`:

```bash
#!/bin/bash
# -v/--verbose, -o/--output FILE, --output=FILE, without getopt(1).
usage() { echo "usage: $0 [-v] [-o FILE] [file ...]" >&2; exit 1; }
verbose=0
out=report.txt
while [ $# -gt 0 ]; do
  case $1 in
    -v|--verbose) verbose=1; shift ;;
    -o|--output)
      [ $# -ge 2 ] || { echo "$0: $1 needs a value" >&2; usage; }
      out=$2; shift 2 ;;
    --output=*) out=${1#--output=}; shift ;;
    --) shift; break ;;
    -?*) echo "$0: unknown option: $1" >&2; usage ;;
    *) break ;;
  esac
done
echo "verbose=$verbose out=$out"
for f in "$@"; do echo "file: $f"; done
```

```console
$ chmod +x opts.sh
$ ./opts.sh -v --output result.txt a.log; echo "exit $?"
verbose=1 out=result.txt
file: a.log
exit 0
$ ./opts.sh --output="my result.txt" -- -v.log "b c.log"; echo "exit $?"
verbose=0 out=my result.txt
file: -v.log
file: b c.log
exit 0
$ ./opts.sh -o; echo "exit $?"
./opts.sh: -o needs a value
usage: ./opts.sh [-v] [-o FILE] [file ...]
exit 1
$ ./opts.sh --verbos a.log; echo "exit $?"
./opts.sh: unknown option: --verbos
usage: ./opts.sh [-v] [-o FILE] [file ...]
exit 1
```

Its limits:

```console
$ ./opts.sh -vo x; echo "exit $?"
./opts.sh: unknown option: -vo
usage: ./opts.sh [-v] [-o FILE] [file ...]
exit 1
$ ./opts.sh a.log -v; echo "exit $?"
verbose=0 out=report.txt
file: a.log
file: -v
exit 0
$ ./opts.sh -o -v a.log; echo "exit $?"
verbose=0 out=-v
file: a.log
exit 0
$ ./opts.sh - a.log; echo "exit $?"
verbose=0 out=report.txt
file: -
file: a.log
exit 0
```

Grouped short options (`-vo x`) are refused; options after the first file
name are file names (the util-linux docs say GNU getopt moves them to the
front; not tested here); and `-o` takes the next argument as its value even
when it looks like an option, so `-o -v` writes to a file named `-v`. A lone
`-` is left as a file name, the usual "stdin" meaning. If you need grouping,
use Fix 1 for the short options.

## If the script must keep GNU getopt

Make it stop on macOS instead of running with the wrong arguments.
According to the util-linux man page, GNU getopt `-T` exits 4; on this Mac
it exits 0 (shown above). Put this at the top (it also works under
`set -e`):

```bash
#!/bin/bash
set -e
# util-linux docs: GNU getopt -T exits 4. macOS getopt exits 0.
rc=0
getopt -T >/dev/null 2>&1 || rc=$?
if [ "$rc" -ne 4 ]; then
  echo "$0: needs GNU getopt (getopt -T gave $rc, not 4)" >&2
  exit 1
fi
echo "GNU getopt found"
```

Saved as `need-gnu-getopt.sh`:

```console
$ chmod +x need-gnu-getopt.sh
$ ./need-gnu-getopt.sh -v; echo "exit $?"
./need-gnu-getopt.sh: needs GNU getopt (getopt -T gave 0, not 4)
exit 1
$ PATH=/nonexistent /bin/bash ./need-gnu-getopt.sh; echo "exit $?"
./need-gnu-getopt.sh: needs GNU getopt (getopt -T gave 127, not 4)
exit 1
```

With no `getopt` on the `PATH` at all, the shell's "command not found"
status 127 stops it too.

Homebrew has GNU getopt as the `gnu-getopt` formula, and says it is
keg-only (not linked into your `PATH`):

```console
$ brew info gnu-getopt | sed -n '1p;7,9p'
==> gnu-getopt: stable 2.42.4 (bottled) [keg-only]
==> Caveats
gnu-getopt is keg-only, which means it was not symlinked into /opt/homebrew,
because macOS provides BSD getopt.
```

So installing it does not change what plain `getopt` runs. I did not
install it for this post; the "4" side of the check is from the util-linux
documentation, not from a run here.

Clean up:

```console
$ cd /
$ rm -r "${T:?}"
```

## Checklist

- macOS `/usr/bin/getopt` is BSD: `getopt optstring args...`. No `-o`,
  `--long`, `-n`, `-T`.
- The GNU idiom `getopt -o vo: --long ... -- "$@"` exits 0 and returns all
  arguments unparsed: options are ignored and turn into file names.
  `|| exit 1` and `set -e` don't catch it.
- `getopt -T` / `getopt --test` exit 0 on macOS. GNU getopt exits 4
  (per the util-linux docs), so check for exactly 4.
- Even the BSD form breaks arguments with spaces and turns `--output` into
  `-o utput` with "illegal option -- -".
- Short options: use the built-in `getopts`. Long options: a
  `while [ $# -gt 0 ]; case $1 in` loop, with `--opt=*` and a check that a
  value follows.
- Test a script's option parsing on the Mac with an option you can see in
  the output (`-v`), not just "it exited 0".

Related: [macOS `bash` `declare -A: invalid option`](/2026/11/macos-bash-declare-a-invalid-option-associative-array-bash-3-2/)
and [macOS `mv: illegal option -- t`](/2026/11/macos-mv-illegal-option-t-xargs-mv-t-moves-nothing-exit-0/).

*Tested on 2026-12-02 on macOS 26.5.2 (Apple silicon) with `/usr/bin/getopt`
(shell_cmds-329), `/bin/bash` 3.2.57, zsh 5.9, in `env -i` with
`PATH=/usr/bin:/bin:/usr/sbin:/sbin` (plus `/opt/homebrew/bin` for
`brew info`, Homebrew 7.0.17).
Not tested: GNU getopt (util-linux, Linux or Homebrew `gnu-getopt`), bash 4/5,
older macOS versions.*
