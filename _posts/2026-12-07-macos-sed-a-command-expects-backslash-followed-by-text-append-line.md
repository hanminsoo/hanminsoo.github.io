---
title: "macOS sed: \"command a expects \\ followed by text\" / \"extra characters after \\ at the end of a command\" when appending a line"
description: >-
  On a Mac, `sed '/^\[server\]/a gzip = true' app.ini` fails with
  "command a expects \ followed by text", and `a\ text` written on
  one line fails with "extra characters after \ at the end of a command"
  (exit 1; `i` and `c` the same). A script that does
  `sed -i '' '/re/a text' "$f"; echo done` leaves the file unchanged and
  exits 0. BSD sed wants `a\`, a newline, then the text. Even then it is
  quiet about three things: `\n` in the text becomes `n` and other
  backslashes vanish, `$a` glues the text onto a last line that has no
  newline (`DEBUG=0LOG_LEVEL=info`), and `$a` on an empty file adds
  nothing. Fixes: the two-line form, awk with ENVIRON for text from
  variables, and `printf >>` after checking the last byte. Reproduced
  with /usr/bin/sed on macOS 26.
tags: [macos, sed, shell, bsd]
---

A script that adds one line to a config file, run on a Mac:

```console
$ ./add-gzip.sh app.ini; echo "exit $?"
sed: 1: "/^\[server\]/a gzip = t ...": command a expects \ followed by text
gzip enabled in app.ini
exit 0
$ cat app.ini
[server]
port = 8080
[log]
level = warn
```

sed refused the script, the file is unchanged, and the script still says
"gzip enabled" and exits 0. The `a` (append) command is written the GNU
way, with the text on the same line. macOS `sed` does not accept that,
and the one-line spelling `a\ text` (backslash, then the text on the
same line) fails too, with a different message.

## Reproduce

In a scratch folder (`T=$(mktemp -d); cd "$T"`), save this as
`add-gzip.sh` and `chmod +x add-gzip.sh`. It already uses the macOS
form of `-i` (`-i ''`), so the `-i` problem from
[this post](/2026/10/macos-sed-i-command-c-expects-invalid-command-code/)
is not what fails here:

```sh
#!/bin/sh
# add-gzip.sh FILE: turn on gzip in the [server] section
f=${1:?usage: add-gzip.sh FILE}
sed -i '' '/^\[server\]/a gzip = true' "$f"
echo "gzip enabled in $f"
```

And the config file:

```console
$ printf '[server]\nport = 8080\n[log]\nlevel = warn\n' > app.ini
```

Running the script gives the output at the top. The same `sed` line
by hand, with its exit status (in the message sed cuts a longer script
off and adds `...`):

```console
$ sed '/^\[server\]/a gzip = true' app.ini; echo "exit $?"
sed: 1: "/^\[server\]/a gzip = t ...": command a expects \ followed by text
exit 1
```

The usual next try, a backslash after `a` and the text on the same line,
gets another error. `i` (insert) and `c` (change) behave the same way:

```console
$ sed '/^\[server\]/a\ gzip = true' app.ini; echo "exit $?"
sed: 1: "/^\[server\]/a\ gzip =  ...": extra characters after \ at the end of a command
exit 1
$ sed '/^\[server\]/i\ # main' app.ini; echo "exit $?"
sed: 1: "/^\[server\]/i\ # main
": extra characters after \ at the end of i command
exit 1
$ sed '/^level/c\ level = info' app.ini; echo "exit $?"
sed: 1: "/^level/c\ level = info
": extra characters after \ at the end of c command
exit 1
```

## Why

`man sed` on this Mac lists the commands as

```
     [1addr]a\
     text    Write text to standard output immediately before each attempt to
```

and says: "The argument text consists of one or more lines. To embed a
newline in the text, precede it with a backslash. Other backslashes in
text are deleted and the following character taken literally."

So the macOS (BSD) `sed` wants `a`, a backslash, a **newline**, and then
the text. Text after `a\ ` on the same line gives the error above. The
[GNU sed manual ("Other Commands")](https://www.gnu.org/software/sed/manual/html_node/Other-Commands.html) describes the one-line `a text`
form, and splitting `a\` and the text over two `-e` arguments, as GNU
extensions; I did not test GNU sed for this post.

## The form that works

Put a real newline after `a\`, inside single quotes. The `> ` at the
start of the second line below is the shell's continuation prompt; you
don't type it:

```console
$ sed '/^\[server\]/a\
> gzip = true' app.ini
[server]
gzip = true
port = 8080
[log]
level = warn
```

More lines: end every line but the last with a backslash. `i\` and `c\`
take the same shape:

```console
$ sed '/^\[log\]/a\
> path = /var/log/app\
> rotate = 7' app.ini
[server]
port = 8080
[log]
path = /var/log/app
rotate = 7
level = warn
$ sed '/^level/c\
> level = info' app.ini
[server]
port = 8080
[log]
level = info
```

Leading spaces in the text are kept here (`/usr/bin/sed` from
text_cmds-199):

```console
$ sed '/^port/a\
>     # comment' app.ini | cat -e
[server]$
port = 8080$
    # comment$
[log]$
level = warn$
```

For a one-liner in zsh (and bash, see the note at the end), `$'…'`
turns `\n` into the newline.
The backslash before it has to be doubled:

```console
$ sed $'/^\\[server\\]/a\\\ngzip = true' app.ini
[server]
gzip = true
port = 8080
[log]
level = warn
```

Splitting the command over two `-e` arguments does **not** work with
this sed. The second `-e` is read as a command of its own, so `gzip`
starts with `g` — a sed command ("Replace the contents of the pattern
space with the contents of the hold space", `man sed`) that takes no
text, so the rest is "extra characters":

```console
$ sed -e '/^\[server\]/a\' -e 'gzip = true' app.ini; echo "exit $?"
sed: 1: "gzip = true
": extra characters at the end of g command
exit 1
```

## Three things the working form gets wrong without an error

### 1. Backslashes in the text disappear

As the man page says, a backslash in the text is deleted. `\n` becomes
`n`, and a Windows path loses its separators. Exit 0 both times:

```console
$ sed '/^\[log\]/a\
> path = C:\logs\new' app.ini; echo "exit $?"
[server]
port = 8080
[log]
path = C:logsnew
level = warn
exit 0
$ sed '/^\[log\]/a\
> one\ntwo' app.ini; echo "exit $?"
[server]
port = 8080
[log]
onentwo
level = warn
exit 0
```

This matters when the text comes from a variable — you don't see the
backslashes being dropped.

### 2. `$a` on a file without a final newline joins two lines

A file can end without a final `\n` — here one is written with
`printf`. Appending with `$a` then glues the new text onto the old last
line:

```console
$ printf 'PORT=8080\nDEBUG=0' > .env
$ sed -i '' '$a\
> LOG_LEVEL=info' .env; echo "exit $?"
exit 0
$ cat .env
PORT=8080
DEBUG=0LOG_LEVEL=info
```

`DEBUG` is now `0LOG_LEVEL=info`, and `LOG_LEVEL` is not set at all.

### 3. `$a` on an empty file adds nothing

An empty file has no last line, so `$` never matches:

```console
$ : > empty.txt
$ sed -i '' '$a\
> first' empty.txt; echo "exit $?"
exit 0
$ wc -c < empty.txt
       0
```

## Fix: awk for text in a variable

`awk` prints a string from `ENVIRON` as it is; a value passed with
`awk -v` has its backslash escapes processed:

```console
$ L='a\nb' awk -v l='a\nb' 'BEGIN { print l; print ENVIRON["L"] }'
a
b
a\nb
```

This script inserts a line
after every line that is exactly MARK, refuses when MARK is missing,
and does nothing when the line is already in the file, so running it
twice is safe. Save it as `add-after.sh` and `chmod +x add-after.sh`:

```sh
#!/bin/sh
# add-after.sh FILE MARK LINE: insert LINE after every line that is exactly MARK
set -eu
f=${1:?usage: add-after.sh FILE MARK LINE}
mark=${2:?missing MARK}
line=${3:?missing LINE}
if ! grep -Fxq -- "$mark" "$f"; then
  printf 'add-after.sh: no line %s in %s\n' "$mark" "$f" >&2
  exit 1
fi
if grep -Fxq -- "$line" "$f"; then
  printf 'already in %s: %s\n' "$f" "$line"
  exit 0
fi
tmp=$(mktemp "$f.XXXXXX")
trap 'rm -f "$tmp"' EXIT
MARK=$mark LINE=$line awk '{ print } $0 == ENVIRON["MARK"] { print ENVIRON["LINE"] }' "$f" > "$tmp"
cat "$tmp" > "$f"
printf 'added after %s in %s: %s\n' "$mark" "$f" "$line"
```

- `grep -F -x` and `$0 == …` compare whole lines as plain text, so
  `[server]` needs no regex escaping.
- `cat "$tmp" > "$f"` writes back into the same file, so its mode stays
  as it was (shown below with a `chmod 600` file). It is not an atomic
  replace; if that matters, `mv` the temp file instead and set the mode
  yourself — `mktemp` files are `-rw-------`.

```console
$ chmod 600 app.ini; ls -l app.ini | cut -c1-10
-rw-------
$ ./add-after.sh app.ini '[server]' 'gzip = true'; echo "exit $?"
added after [server] in app.ini: gzip = true
exit 0
$ ./add-after.sh app.ini '[server]' 'gzip = true'; echo "exit $?"
already in app.ini: gzip = true
exit 0
$ ./add-after.sh app.ini '[srv]' 'x = 1'; echo "exit $?"
add-after.sh: no line [srv] in app.ini
exit 1
$ ./add-after.sh app.ini '[log]' 'path = C:\logs\new'
added after [log] in app.ini: path = C:\logs\new
$ cat app.ini
[server]
gzip = true
port = 8080
[log]
path = C:\logs\new
level = warn
$ ls -l app.ini | cut -c1-10
-rw-------
```

## Fix: append at the end with `printf >>`

To add a last line you don't need sed. Check the last byte first:
`$(tail -c 1 "$f")` is empty when the file ends with a newline (command
substitution drops it) and not empty when it doesn't. Save as
`append-line.sh` and `chmod +x append-line.sh`:

```sh
#!/bin/sh
# append-line.sh FILE LINE: add LINE as the last line of FILE
set -eu
f=${1:?usage: append-line.sh FILE LINE}
line=${2:?missing LINE}
if [ -s "$f" ] && [ -n "$(tail -c 1 "$f")" ]; then
  echo >> "$f"    # the last line has no newline: end it first
fi
printf '%s\n' "$line" >> "$f"
```

```console
$ printf 'PORT=8080\nDEBUG=0' > .env
$ ./append-line.sh .env LOG_LEVEL=info; cat .env
PORT=8080
DEBUG=0
LOG_LEVEL=info
$ ./append-line.sh empty.txt first; cat empty.txt
first
```

If FILE does not exist, `>>` creates it:

```console
$ ./append-line.sh new.txt hello; cat new.txt
hello
```

When you are done: `cd; rm -r "$T"`.

## Checklist

- macOS `sed` errors on `a text` ("command a expects \ followed by
  text") and on `a\ text` on one line ("extra characters after \ at the
  end of a command"); `i` and `c` the same. Exit 1.
- A script that does not check sed's exit status keeps going and exits
  0; with `sed -i ''` the file is simply unchanged.
- Working form: `a\`, newline, text; end extra text lines with `\`.
  `$'…\\\n…'` for a one-liner in zsh. Two `-e` arguments don't work.
- In the text, backslashes are deleted: `\n` → `n`, `C:\logs` → `C:logs`.
- `$a` joins onto a last line without a newline, and does nothing on an
  empty file.
- Text from a variable: awk with `ENVIRON`, not sed and not `awk -v`.
- Appending a last line: `printf '%s\n' "$line" >> "$f"` after adding a
  missing final newline.

Related: [macOS `sed -i`: "invalid command code"](/2026/10/macos-sed-i-command-c-expects-invalid-command-code/),
[`sed 0,/re/` does nothing](/2026/11/macos-sed-0-regex-first-match-only-does-nothing-exit-0/).

*Tested on 2026-12-07 on macOS 26.5.2 (Apple silicon) with `/usr/bin/sed`
(text_cmds-199 per `what /usr/bin/sed`), `/usr/bin/awk`, `/usr/bin/grep`,
`/usr/bin/tail`, and `/bin/sh` (bash 3.2.57) for the scripts; console
commands run by zsh 5.9 (`zsh -f`) started with `env -i`,
`PATH=/usr/bin:/bin:/usr/sbin:/sbin` and `TZ=UTC`, in a fresh
`mktemp -d` folder. The two-line `a\` command and the `$'…'` one-liner
were also run from the post with `/bin/bash` 3.2.57 and `/bin/sh`, same
output. Not tested: GNU sed (Linux or Homebrew `gsed`),
older macOS versions, Intel Macs.*
