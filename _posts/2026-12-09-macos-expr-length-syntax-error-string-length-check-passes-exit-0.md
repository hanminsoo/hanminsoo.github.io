---
title: "macOS `expr: syntax error` — `expr length \"$s\"` leaves the length empty and a too-long title passes the check, exit 0"
description: >-
  macOS expr (shell_cmds) has no length, substr, index or match: `expr
  length "$s"` prints "expr: syntax error" and exits 2. In a script,
  `len=$(expr length "$title")` is empty, `[ "$len" -gt 50 ]` prints
  "integer expression expected", and a 71-character title is accepted with
  exit 0. The portable `expr "$s" : '.*'` works but counts bytes even in a
  UTF-8 locale and exits 1 on an empty string (a silent stop under set -e).
  Use `${#s}` — and know that it counts bytes in the C locale.
date: 2026-12-09
tags: [macos, expr, shell, bsd, posix]
---

A check that should reject titles longer than 50 characters, run on a Mac
with a 71-character title:

```console
$ ./check-title.sh "Fix crash when the config file is missing a trailing newline at the end"; echo "exit $?"
expr: syntax error
./check-title.sh: line 5: [: : integer expression expected
ok ( characters)
exit 0
```

Two error lines, then "ok" and exit 0. In a hook or CI log, or with stderr
thrown away, only the "ok" is left:

```console
$ ./check-title.sh "Fix crash when the config file is missing a trailing newline at the end" 2>/dev/null; echo "exit $?"
ok ( characters)
exit 0
```

The script uses `expr length`, which GNU expr documents (Linux). macOS
`expr` doesn't have it.

## Reproduce

In a scratch folder:

```console
$ T=$(mktemp -d)
$ cd "$T"
```

Save this as `check-title.sh`:

```sh
#!/bin/sh
# check-title.sh TITLE — reject titles over 50 characters
title=$1
len=$(expr length "$title")
if [ "$len" -gt 50 ]; then
  echo "too long: $len characters (max 50)" >&2
  exit 1
fi
echo "ok ($len characters)"
```

```console
$ chmod +x check-title.sh
$ ./check-title.sh "Fix crash when the config file is missing a trailing newline at the end"; echo "exit $?"
expr: syntax error
./check-title.sh: line 5: [: : integer expression expected
ok ( characters)
exit 0
```

`expr` fails with exit 2, so `len` is empty. `[ "" -gt 50 ]` is not a
number comparison at all: `[` prints the error and returns 2, the `if`
treats that as false, and the script goes on to "ok".

`set -e` does catch this one, because the failing command is the
assignment itself, not an `if` condition:

```console
$ sh -e ./check-title.sh "Fix crash when the config file is missing a trailing newline at the end"; echo "exit $?"
expr: syntax error
exit 2
```

## Why: macOS expr has no `length`, `substr`, `index` or `match`

All four GNU string keywords fail the same way:

```console
$ expr length "hello"; echo "exit $?"
expr: syntax error
exit 2
$ expr substr "hello" 1 3; echo "exit $?"
expr: syntax error
exit 2
$ expr index "hello" l; echo "exit $?"
expr: syntax error
exit 2
$ expr match "v1.24.3" 'v\([0-9]*\)'; echo "exit $?"
expr: syntax error
exit 2
```

`man expr` on macOS says so near the end:

```console
$ man expr | col -b | grep -B1 -A1 'undefined results'
     According to the POSIX standard, the use of string arguments length,
     substr, index, or match produces undefined results.  In this version of
     expr, these arguments are treated just as their respective string values.
```

"Treated as string values" means a lone keyword is just a word:

```console
$ expr length; echo "exit $?"
length
exit 0
```

With an operand after it, `length "hello"` is two strings with no operator
between them — a syntax error. According to the
[GNU coreutils manual](https://www.gnu.org/software/coreutils/manual/html_node/String-expressions.html),
GNU expr has all four keywords; I did not run GNU expr.

## The portable `expr` spelling, and three ways it still bites

POSIX `expr` has one string operator, `:` (match a basic regex anchored at
the start; print the length of the match, or the `\(…\)` group). It works on
macOS:

```console
$ expr "hello" : '.*'; echo "exit $?"
5
exit 0
$ expr "v1.24.3" : 'v\([0-9]*\)'; echo "exit $?"
1
exit 0
```

But as a length check it has problems. Save this as `check-title-expr.sh`:

```sh
#!/bin/sh
# check-title-expr.sh TITLE — same check, POSIX expr spelling, set -e
set -e
title=$1
len=$(expr "$title" : '.*')
if [ "$len" -gt 50 ]; then
  echo "too long: $len characters (max 50)" >&2
  exit 1
fi
echo "ok ($len characters)"
```

```console
$ chmod +x check-title-expr.sh
$ ./check-title-expr.sh "Fix typo"; echo "exit $?"
ok (8 characters)
exit 0
$ ./check-title-expr.sh ""; echo "exit $?"
exit 1
$ ./check-title-expr.sh "+"; echo "exit $?"
expr: syntax error
exit 2
$ LC_ALL=en_US.UTF-8 ./check-title-expr.sh "Corrige l'élément sélectionné après la mise à jour"; echo "exit $?"
too long: 56 characters (max 50)
exit 1
```

1. **Empty title: exit 1, no message.** `expr` exits 1 when its result is
   `0` or empty (`man expr`, EXIT STATUS), so under `set -e` the
   assignment stops the script without a word. The same happens to
   `n=$(expr "$n" - 1)` when `n` reaches 1.
2. **A title that looks like an operator** (`+`, `(`) is parsed as one:
   syntax error. `man expr` suggests `expr \( "X$a" : ".*" \) - 1` for that.
3. **Bytes, not characters.** The French title is 50 characters, but
   `expr` reported 56 — its length in UTF-8 bytes — even with
   `LC_ALL=en_US.UTF-8`. macOS `awk`'s `length()` counted 56 too:

```console
$ t="Corrige l'élément sélectionné après la mise à jour"
$ LC_ALL=en_US.UTF-8 expr "$t" : '.*'
56
$ LC_ALL=en_US.UTF-8 awk -v s="$t" 'BEGIN { print length(s) }'
56
$ printf '%s' "$t" | LC_ALL=en_US.UTF-8 wc -m
      50
```

## Fix: `${#var}`

The shell already knows the length of a variable. `${#title}` is POSIX, works
in `/bin/sh` (bash 3.2 on macOS), bash, zsh and dash, and — being an
expansion, not a command — has no exit status to trip `set -e`. Save this as `check-title-fixed.sh`:

```sh
#!/bin/sh
# check-title-fixed.sh TITLE — reject empty titles and titles over 50 characters
max=50
title=$1
len=${#title}
if [ "$len" -eq 0 ]; then
  echo "empty title" >&2
  exit 1
fi
if [ "$len" -gt "$max" ]; then
  echo "too long: $len characters (max $max)" >&2
  exit 1
fi
echo "ok ($len characters)"
```

```console
$ chmod +x check-title-fixed.sh
$ ./check-title-fixed.sh "Fix crash when the config file is missing a trailing newline at the end"; echo "exit $?"
too long: 71 characters (max 50)
exit 1
$ ./check-title-fixed.sh "Fix typo"; echo "exit $?"
ok (8 characters)
exit 0
$ ./check-title-fixed.sh ""; echo "exit $?"
empty title
exit 1
$ ./check-title-fixed.sh "+"; echo "exit $?"
ok (1 characters)
exit 0
```

### `${#var}` follows the locale

`${#title}` counts characters in a UTF-8 locale and bytes in the C locale.
Your terminal is probably UTF-8, but anything run under `env -i` has no
`LANG` and gets C — and so did a test LaunchAgent here (`/bin/sh -c` with
`RunAtLoad`): its `locale` printed `LANG=""`, and `${#t}` of `naïve` was 6.

```console
$ LC_ALL=en_US.UTF-8 ./check-title-fixed.sh "$t"; echo "exit $?"
ok (50 characters)
exit 0
$ LC_ALL=C ./check-title-fixed.sh "$t"; echo "exit $?"
too long: 56 characters (max 50)
exit 1
$ env -i /bin/sh -c 'locale | head -1'
LANG=""
```

Decide which one the limit is about. For "characters a person sees", set a
UTF-8 locale where the script runs (check that it exists with `locale -a`).
For a byte limit — a file name, a field size — set `LC_ALL=C` so the answer
doesn't depend on who runs it.

## The other keywords

- `expr match "$s" 're'` → `expr "$s" : 're'` (anchored at the start; prints
  the `\(…\)` group or the match length). Remember the exit 1 on an empty or
  `0` result.
- `expr substr "$s" 1 4` → `${s:0:4}` works in bash, zsh and macOS
  `/bin/sh`, but not in dash. `printf '%.4s'` is POSIX, but bash 3.2 counts
  bytes and can cut a character in half:

```console
$ LC_ALL=en_US.UTF-8 sh -c 's=$1; printf "%s\n" "${s:0:4}"' _ "caféx"
café
$ LC_ALL=en_US.UTF-8 sh -c 'printf "%.4s" "$1"' _ "caféx" | od -c
0000000    c   a   f 303                                                
0000004
$ dash -c 's=abcdef; echo ${s:0:3}'; echo "exit $?"
dash: 1: Bad substitution
exit 2
```

For prefixes and suffixes, `${s#v}`, `${s%%-*}` and friends are POSIX and
avoid counting altogether.

Clean up:

```console
$ cd /
$ rm -r "${T:?}"
```

## Checklist

- macOS `expr length|substr|index|match …` prints "expr: syntax error" and
  exits 2. `len=$(expr length "$s")` leaves `len` empty.
- An empty number in `[ "$len" -gt 50 ]` prints "integer expression
  expected" and the `if` takes the false branch — the check passes, exit 0.
  `set -e` stops at the assignment; an `if` condition would not.
- `expr "$s" : '.*'` runs on macOS, but exits 1 for an empty string (silent
  stop under `set -e`), fails on `+` or `(`, and counts bytes even in UTF-8.
- Use `${#s}` for length. It counts characters in a UTF-8 locale and bytes
  in C (`env -i`, a launchd job here) — set the locale you mean.
- For substrings: `${s:0:n}` in bash/zsh/macOS sh (not dash); prefer
  `${s#…}` / `${s%…}` when you can.

Related: [macOS `numfmt: command not found` — the size check passes every
file](/2026/11/macos-numfmt-command-not-found-exit-127-human-readable-bytes-awk/).

*Tested on 2026-12-09 on macOS 26.5.2 (Apple silicon) with `/bin/expr`
(shell_cmds-329 per `what /bin/expr`), `/usr/bin/awk`, `/usr/bin/wc`,
`/bin/dash` and `/bin/sh` (bash 3.2.57) for the scripts; console commands
run by zsh 5.9 (`zsh -f`) started with `env -i`,
`PATH=/usr/bin:/bin:/usr/sbin:/sbin` and `TZ=UTC`, locale C unless set on
the command line. Not tested: GNU coreutils expr (Linux or Homebrew
`gexpr`), other macOS versions, Intel Macs.*
