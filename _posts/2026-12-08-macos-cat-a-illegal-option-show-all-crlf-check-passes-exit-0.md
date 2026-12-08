---
title: "macOS `cat: illegal option -- A` — the CRLF check pipes `cat -A` into grep, says \"line endings OK\" and exits 0"
description: >-
  macOS cat (text_cmds) has no -A, -E, -T or --show-all: `cat -A file`
  prints "cat: illegal option -- A" plus usage and exits 1. Piped into
  `grep -q '\^M\$$'` to catch Windows line endings, the failure looks the
  same as "no match", so a CRLF check reports "line endings OK" and exits 0
  on a file full of CRs — pipefail and `sh -e` don't change that. The macOS
  spelling is `cat -vet`, but in a UTF-8 locale it prints a BOM and
  no-break spaces as they are (invisible); use `LC_ALL=C cat -vet`. For a
  script, test for the CR byte with grep and handle grep's exit 2.
date: 2026-12-08
tags: [macos, cat, shell, crlf, bsd]
---

A small check that should fail on files with Windows (CRLF) line endings,
run on a Mac against a file that has them:

```console
$ ./check-crlf.sh app.env; echo "exit $?"
cat: illegal option -- A
usage: cat [-belnstuv] [file ...]
line endings OK
exit 0
```

`cat` complains, and the check passes anyway. In a pre-commit hook or a CI
log the two `cat` lines are easy to miss; with stderr thrown away there is
nothing left but the good news:

```console
$ ./check-crlf.sh app.env good.env 2>/dev/null; echo "exit $?"
line endings OK
exit 0
```

The file still has a carriage return at the end of every line, and it
matters: sourced into a shell, `MODE=prod` is really `MODE=prod\r` (shown
further down).

## Reproduce

In a scratch folder, one file with CRLF line endings and one without:

```console
$ T=$(mktemp -d)
$ cd "$T"
$ printf 'MODE=prod\r\nPORT=8080\r\n' > app.env
$ printf 'MODE=prod\nPORT=8080\n' > good.env
```

Save this as `check-crlf.sh`. It uses the Linux way of making invisible
characters visible — GNU `cat -A` prints a CR as `^M` and marks each line
end with `$` — and looks for `^M$`:

```sh
#!/bin/sh
# check-crlf.sh FILE... — fail if a file has Windows (CRLF) line endings
status=0
for f in "$@"; do
  if cat -A "$f" | grep -q '\^M\$$'; then
    echo "CRLF: $f"
    status=1
  fi
done
[ "$status" -eq 0 ] && echo "line endings OK"
exit "$status"
```

```console
$ chmod +x check-crlf.sh
$ ./check-crlf.sh app.env; echo "exit $?"
cat: illegal option -- A
usage: cat [-belnstuv] [file ...]
line endings OK
exit 0
$ ./check-crlf.sh app.env good.env 2>/dev/null; echo "exit $?"
line endings OK
exit 0
$ sh -e ./check-crlf.sh app.env 2>/dev/null; echo "exit $?"
line endings OK
exit 0
```

`sh -e` does not stop it: a failing command inside an `if` condition never
triggers `-e`.

## Why: no `-A`, `-E`, `-T` or long options in macOS cat

The usage line is the whole option list: `-b -e -l -n -s -t -u -v`.

```console
$ cat -A app.env; echo "exit $?"
cat: illegal option -- A
usage: cat [-belnstuv] [file ...]
exit 1
$ cat --show-all app.env 2>&1 | head -1
cat: illegal option -- -
$ cat -E app.env 2>&1 | head -1
cat: illegal option -- E
$ cat -T app.env 2>&1 | head -1
cat: illegal option -- T
```

`cat` exits 1 with nothing on stdout, so `grep -q` reads an empty pipe and
exits 1 — "no match". A file with CRs and a file without give the same
answer, and `pipefail` doesn't separate them either, because `cat`'s
failure is also 1:

```console
$ cat -A app.env 2>/dev/null | grep -q '\^M\$$'; echo "exit $?"
exit 1
$ cat -A good.env 2>/dev/null | grep -q '\^M\$$'; echo "exit $?"
exit 1
$ set -o pipefail
$ cat -A app.env 2>/dev/null | grep -q '\^M\$$'; echo "exit $?"
exit 1
$ cat -A good.env 2>/dev/null | grep -q '\^M\$$'; echo "exit $?"
exit 1
$ set +o pipefail
```

The grep pattern itself is fine. Give it the same kind of output from a
`cat` that runs, and it matches:

```console
$ cat -vet app.env
MODE=prod^M$
PORT=8080^M$
$ cat -vet app.env | grep -q '\^M\$$'; echo "exit $?"
exit 0
```

## Looking at a file: `cat -vet`, and `LC_ALL=C` for non-ASCII

On macOS, `-v` shows control characters as `^X`, `-e` adds the `$` at line
ends and `-t` shows tabs as `^I` (`man cat`; `-e` and `-t` both imply `-v`).
So `cat -vet` is the spelling of GNU `-A` for tabs, CRs and line ends.
According to the
[GNU coreutils manual](https://www.gnu.org/software/coreutils/manual/html_node/cat-invocation.html), GNU `-A` is `-vET`, and GNU `-e` and
`-t` are `-vE` and `-vT`, so `cat -vet` should work there too — I did not
run GNU cat.

```console
$ printf 'name\tvalue \r\n' > table.txt
$ cat -vet table.txt
name^Ivalue ^M$
$ cat -e table.txt
name	value ^M$
$ file app.env table.txt
app.env:   ASCII text, with CRLF line terminators
table.txt: ASCII text, with CRLF line terminators
```

(`-e` alone leaves the tab as a tab. The space before `^M` is the trailing
space in the file.)

One catch. `man cat` says non-ASCII bytes print as `M-` plus a character,
but in a UTF-8 locale macOS `cat -v` passed the UTF-8 characters I tried
through unchanged — including invisible ones you may be looking for, a
byte order mark (U+FEFF) and a no-break space (U+00A0):

```console
$ printf '\357\273\277MODE=prod\n' > bom.env
$ printf 'MODE=\302\240prod\n' > nbsp.env
$ LC_ALL=en_US.UTF-8 cat -vet bom.env nbsp.env
﻿MODE=prod$
MODE= prod$
$ LC_ALL=C cat -vet bom.env nbsp.env
M-oM-;M-?MODE=prod$
MODE=M-BM- prod$
$ LC_ALL=en_US.UTF-8 sed -n l bom.env nbsp.env
\357\273\277MODE=prod$
MODE= prod$
$ od -c nbsp.env
0000000    M   O   D   E   = 302 240   p   r   o   d  \n                
0000014
```

The first output has the three BOM bytes in front of `MODE`, and the
"space" in the second line is the two bytes `302 240`; on screen they look
like a plain line and a plain space. With `LC_ALL=C` every non-ASCII byte
shows up. `sed -n l` caught the BOM but not the no-break space. If you
don't know what you're looking for, use `LC_ALL=C cat -vet` or `od -c`.
(Check your own locale with `locale`; this run set it explicitly.)

## Fix: test for the CR byte, not for what `cat` draws

A script doesn't need the picture. Save this as `check-crlf-fixed.sh`:

```sh
#!/bin/sh
# check-crlf-fixed.sh FILE... — fail if a file contains a carriage return
cr=$(printf '\r')
status=0
for f in "$@"; do
  LC_ALL=C grep -q -- "$cr" "$f"
  case $? in
    0) echo "CR found: $f"; [ "$status" -eq 0 ] && status=1 ;;
    1) ;;
    *) echo "cannot check: $f" >&2; status=2 ;;
  esac
done
[ "$status" -eq 0 ] && echo "line endings OK"
exit "$status"
```

- `$(printf '\r')` puts a real CR byte in the pattern. Command substitution
  only strips trailing newlines, so the CR stays.
- grep exits 0 for a match, 1 for none and 2 for an error. The `case`
  keeps "could not read the file" apart from "clean", which the `cat | grep`
  version could not. Once a file fails with 2, a later CR hit does not
  lower it to 1.
- It reports any CR, not only one before a newline. For config files
  that's what you want.

```console
$ chmod +x check-crlf-fixed.sh
$ ./check-crlf-fixed.sh app.env good.env; echo "exit $?"
CR found: app.env
exit 1
$ ./check-crlf-fixed.sh good.env; echo "exit $?"
line endings OK
exit 0
$ ./check-crlf-fixed.sh missing.env; echo "exit $?"
grep: missing.env: No such file or directory
cannot check: missing.env
exit 2
```

Why the CRs matter — source the file and compare:

```console
$ . ./app.env
$ [ "$MODE" = prod ] && echo prod || echo "not prod"
not prod
$ printf '%s' "$MODE" | od -c
0000000    p   r   o   d  \r                                            
0000005
```

To remove them, `perl -pi` rewrites the file in place; here it kept the
file's mode:

```console
$ chmod 600 app.env
$ perl -pi -e 's/\r$//' app.env
$ stat -f '%Lp %z bytes' app.env
600 20 bytes
$ ./check-crlf-fixed.sh app.env; echo "exit $?"
line endings OK
exit 0
```

Clean up:

```console
$ cd /
$ rm -r "${T:?}"
```

## Checklist

- macOS `cat` takes only `-b -e -l -n -s -t -u -v`. `cat -A`, `-E`, `-T`
  and `--show-all` print "illegal option" plus usage and exit 1.
- `cat -A f | grep -q …` can't tell "cat failed" from "no match": both
  are exit 1, with or without `pipefail`, and `sh -e` ignores `if`
  conditions. A check written this way passes on every file.
- To look at a file on macOS: `cat -vet` (`^I` tab, `^M` CR, `$` line end).
- In a UTF-8 locale `cat -v` shows a BOM and no-break spaces as they are,
  i.e. invisibly. Use `LC_ALL=C cat -vet` or `od -c`.
- In scripts, test for the byte: `LC_ALL=C grep -q -- "$(printf '\r')" "$f"`,
  and treat grep's exit 2 as an error, not as "clean".
- `file f` says "with CRLF line terminators" — handy for a quick look.

Related: [macOS `base64: invalid argument` — the script still exits 0](/2026/12/macos-base64-invalid-argument-file-w0-empty-output-exit-64/).

*Tested on 2026-12-08 on macOS 26.5.2 (Apple silicon) with `/bin/cat`
(text_cmds-199 per `what /bin/cat`), `/usr/bin/grep` 2.6.0-FreeBSD,
`/usr/bin/file`, `/usr/bin/perl` and `/bin/sh` (bash 3.2.57) for the
scripts; console commands run by an interactive zsh 5.9 (`zsh -f -i`,
commands fed on stdin) started with `env -i`,
`PATH=/usr/bin:/bin:/usr/sbin:/sbin` and `TZ=UTC`, locale C unless set on
the command line. Not tested: GNU coreutils cat (Linux or Homebrew `gcat`),
other macOS versions, Intel Macs.*
