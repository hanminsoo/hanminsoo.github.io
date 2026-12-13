---
title: "macOS `sed 's/.*/\\U&/'` prints a literal U instead of uppercasing — `\\u`, `\\L` too, no error, exit 0"
description: >-
  GNU sed's case conversion in the replacement (\U, \L, \u, \l) is not
  implemented by macOS sed. It does not fail: the letter after the backslash
  is copied as it is, so `echo hello | sed 's/.*/\U&/'` prints "Uhello" and
  exits 0. A script that builds an env var name this way writes
  "Udb_host=localhost". Use tr '[:lower:]' '[:upper:]', awk toupper(), or
  perl's \U and \u.
date: 2026-12-13
tags: [macos, sed, shell, bsd, awk, perl]
---

A small script that appends `NAME=value` lines to an env file, upper-casing
the name with sed. On a Mac:

```console
$ ./mkenv.sh db_host localhost; echo "exit $?"
wrote Udb_host
exit 0
```

`Udb_host`, not `DB_HOST`. No error message, exit 0, and the script's own
"wrote" line looks fine at a glance. The env file now has a variable nobody
reads:

```console
$ ./mkenv.sh db_port 5432 2>/dev/null
$ cat app.env
Udb_host=localhost
Udb_port=5432
```

The `\U` in `sed 's/.*/\U&/'` is documented in the GNU sed manual (the Linux
sed); I did not run GNU sed here. macOS sed treats `\U` as "an escaped U" and
just prints the `U`.

## Reproduce

In a scratch folder:

```console
$ T=$(mktemp -d)
$ cd "$T"
```

Save this as `mkenv.sh`:

```sh
#!/bin/sh
# mkenv.sh name value — append NAME=value to app.env
key=$(printf '%s\n' "$1" | sed 's/.*/\U&/')
printf '%s=%s\n' "$key" "$2" >> app.env
echo "wrote $key"
```

```console
$ chmod +x mkenv.sh
$ ./mkenv.sh db_host localhost; echo "exit $?"
wrote Udb_host
exit 0
```

The other three escapes behave the same way: the backslash goes away and the
letter stays.

```console
$ printf 'hello world\n' | sed 's/hello/\u&/'
uhello world
$ printf 'Hello World\n' | sed 's/.*/\L&/'
LHello World
```

`\U` with a second substitution shows it is the letter, not a mode switch:

```console
$ printf 'hello\n' | sed 's/h/\U&/; s/o/\U&/'
UhellUo
```

```console
$ printf 'x\n' | sed 's/x/\l&/'
lx
```

It never errors, so `set -e`, `|| exit 1` and `pipefail` have nothing to catch.

## Fix

For all-lower or all-upper, use `tr` with character classes:

Save this as `mkenv-fixed.sh`:

```sh
#!/bin/sh
# mkenv-fixed.sh name value — append NAME=value to app.env
key=$(printf '%s\n' "$1" | tr '[:lower:]' '[:upper:]')
printf '%s=%s\n' "$key" "$2" >> app.env
echo "wrote $key"
```

```console
$ rm app.env
$ chmod +x mkenv-fixed.sh
$ ./mkenv-fixed.sh db_host localhost
wrote DB_HOST
$ cat app.env
DB_HOST=localhost
```

For the other cases, awk and perl (both ship with macOS):

```console
$ printf 'hello world\n' | tr '[:lower:]' '[:upper:]'
HELLO WORLD
$ printf 'Hello World\n' | awk '{print tolower($0)}'
hello world
$ printf 'hello world\n' | awk '{print toupper(substr($0,1,1)) substr($0,2)}'
Hello world
$ printf 'hello world\n' | awk '{for(i=1;i<=NF;i++)$i=toupper(substr($i,1,1)) substr($i,2)}1'
Hello World
$ printf 'hello world\n' | perl -pe 's/(\w+)/\u$1/g'
Hello World
```

The awk loop rewrites fields, so runs of spaces collapse to one. perl's
replacement does understand `\U`, `\L` and `\E` (end of the conversion), so
the sed one-liner translates almost letter for letter, with `$&` and `$1`
where sed has `&` and `\1`:

```console
$ printf 'hello world\n' | perl -pe 's/.*/\U$&/'
HELLO WORLD
$ printf 'Hello World\n' | perl -pe 's/.*/\L$&/'
hello world
$ printf 'hello world\n' | perl -pe 's/(\w+) (\w+)/\U$1\E $2/'
HELLO world
```

Shell-only versions depend on the shell. bash 3.2, which is what `/bin/sh`
and `/bin/bash` are on this Mac, has no `${s^^}`:

```console
$ bash -c 's=hello; echo "${s^^}"'; echo "exit $?"
bash: ${s^^}: bad substitution
exit 1
$ /bin/sh -c 's=hello; echo "${s^^}"'; echo "exit $?"
/bin/sh: ${s^^}: bad substitution
exit 1
```

In zsh, `${s:u}` (upper) and `${(C)s}` (capitalize) work:

```console
$ zsh -fc 's=hello; echo "${s:u}" "${(C)s}"'
HELLO Hello
```

### Non-ASCII letters

In my setup the shell had no `LANG` set (so the C locale), and there `tr` and
`awk` only changed ASCII letters:

```console
$ echo "café ñ" | tr '[:lower:]' '[:upper:]'
CAFé ñ
$ echo "café ñ" | awk '{print toupper($0)}'
CAFé ñ
```

With a UTF-8 locale they work:

```console
$ echo "café ñ" | LC_ALL=en_US.UTF-8 tr '[:lower:]' '[:upper:]'
CAFÉ Ñ
$ echo "café ñ" | LC_ALL=en_US.UTF-8 awk '{print toupper($0)}'
CAFÉ Ñ
```

A launchd job or cron entry usually runs with no `LANG` either, so set
`LC_ALL=en_US.UTF-8` in the script if names may contain accents. (Here the
`LC_ALL=` prefix went on the command itself; `export` works too. perl needs
`-CS` besides the locale to read and write UTF-8.)

Clean up:

```console
$ cd /
$ rm -r "${T:?}"
```

## Checklist

- macOS sed has no `\U`, `\L`, `\u`, `\l` in the replacement: the letter is
  copied, the output is wrong, exit 0.
- Look for them with `grep -n '\\[ULul]' script.sh` before you trust a Linux
  one-liner. It lists candidate lines to read, and also catches things like
  `C:\\Lib` (see below).
- ASCII upper/lower: `tr '[:lower:]' '[:upper:]'`, or awk `toupper()` /
  `tolower()`.
- Capitalize a word or a first letter: awk `toupper(substr(...)) substr(...)`
  or `perl -pe 's/(\w+)/\u$1/g'`.
- bash 3.2 has no `${s^^}`; zsh has `${s:u}`.
- Non-ASCII: set a UTF-8 `LC_ALL` for `tr` and `awk` (checked in a shell
  with no `LANG`).

Checking a script: a file with the forms above, and one with lines that are not case
conversions:

```console
$ cat bad.sh
sed "s/.*/\U&/" a
sed -E "s/(.)/\U\1/"
sed "s/x/\u\1/"
x=$(sed "s/a/\u$x/")
$ cat ok.sh
sed "s/a/b/"
echo "C:\\users\\Lib"
printf "\\n"
$ grep -n '\\[ULul]' bad.sh; echo "exit $?"
1:sed "s/.*/\U&/" a
2:sed -E "s/(.)/\U\1/"
3:sed "s/x/\u\1/"
4:x=$(sed "s/a/\u$x/")
exit 0
$ grep -n '\\[ULul]' ok.sh; echo "exit $?"
2:echo "C:\\users\\Lib"
exit 0
```

All four lines of `bad.sh` are listed. In `ok.sh` the harmless line 2 is
listed too (`\\Lib`): the grep over-reports, so read each hit.

Related: [macOS `sed -n '0~3p'` "invalid command code ~"](/2026/12/macos-sed-invalid-command-code-tilde-first-step-every-nth-line-sample-empty-exit-0/)
and [macOS `sed` `s/\d+//` / `\+` not working](/2026/11/macos-sed-s-d-plus-not-working-trailing-whitespace-eats-letters/).

*Tested on 2026-12-13 on macOS 26.5.2 (`sw_vers -productVersion`, Apple silicon) with the system
`/usr/bin/sed`, `/usr/bin/tr`, `/usr/bin/awk` (20200816), perl 5.34.1,
bash 3.2.57 and zsh 5.9; console commands run in zsh. Not tested: GNU sed
(Linux or Homebrew `gsed`), other macOS versions, Intel Macs, locales other
than C and en_US.UTF-8.*
