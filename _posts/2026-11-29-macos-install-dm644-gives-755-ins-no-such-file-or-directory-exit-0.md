---
title: "macOS `install -Dm644` gives `-rwxr-xr-x` (exit 0) — and `INS@XXXX: No such file or directory` when the folder is missing"
description: >-
  GNU install's `-D` means "create the parent folders"; macOS install's `-D`
  takes an argument (a DESTDIR for the -M metalog) and does not create
  anything. So `install -Dm644 src dir/file` reads `m644` as that argument,
  never sees `-m`, and installs with the default mode 0755: a config file
  or a `-Dm600` secret comes out `-rwxr-xr-x`, exit 0. If the folder does
  not exist you get "install: dir/INS@SU90fd: No such file or directory"
  (exit 71) instead. Fix: create the folder with `install -d` (or
  `mkdir -p`), then `install -m MODE`.
tags: [macos, install, shell, bash, permissions, bsd]
---

A setup script from a Linux box, run on a Mac. First try:

```console
$ ./setup.sh out; echo "exit $?"
install: out/app/INS@SU90fd: No such file or directory
exit 71
```

A file name nobody wrote (`INS@SU90fd`) that "does not exist". Create the
folder and run it again:

```console
$ mkdir -p out/app
$ ./setup.sh out; echo "exit $?"
installed into out/app
exit 0
$ stat -f '%Sp %N' out/app/*
-rwxr-xr-x out/app/app.conf
-rwxr-xr-x out/app/token
```

Exit 0, but the script asked for `644` and `600`. Both files are
executable, and the token's mode grants read to every user. Nothing
was printed.

## Reproduce

Everything runs in a scratch folder:

```console
$ T=$(mktemp -d)
$ cd "$T"
$ echo 'listen = 127.0.0.1:8080' > app.conf
$ echo 'not-a-real-token' > token
```

Save this as `setup.sh` — the usual GNU way to copy a file into a folder
that may not exist yet, with a mode:

```bash
#!/bin/bash
set -eu
dest=${1:?usage: setup.sh DEST}
install -Dm644 app.conf "$dest/app/app.conf"
install -Dm600 token "$dest/app/token"
echo "installed into $dest/app"
```

```console
$ chmod +x setup.sh
$ ./setup.sh out; echo "exit $?"
install: out/app/INS@SU90fd: No such file or directory
exit 71
$ ls out
ls: out: No such file or directory
```

The `INS@` part changes on every run (it is a temporary name). No folder
was made. Then, with the folder in place:

```console
$ mkdir -p out/app
$ ./setup.sh out; echo "exit $?"
installed into out/app
exit 0
$ stat -f '%Sp %N' out/app/*
-rwxr-xr-x out/app/app.conf
-rwxr-xr-x out/app/token
```

## Why: on macOS, `-D` takes an argument

The two `install`s share the letter, not the meaning. In GNU coreutils
`install`, `-D` is a flag that creates the leading folders of DEST (that's
what the GNU help text says; I didn't run GNU install for this post). The
macOS one wants a value:

```console
$ man install | col -b | grep -A5 '^     -D destdir'
     -D destdir
	     Specify the DESTDIR (top of the file hierarchy) that the items
	     are installed in to.  If -M metalog is in use, a leading string
	     of "destdir" will be removed from the file names logged to the
	     metalog.  This option does not affect where the actual files are
	     installed.
```

Options are parsed the usual way: an option that takes a value takes the
rest of the word, or the next word. So `-Dm600` is `-D m600` — DESTDIR set
to `m600`, which changes nothing without `-M`, and no `-m` at all. Then
the default applies:

```console
$ man install | col -b | grep -A2 '^     -m mode'
     -m mode
	     Specify an alternate mode.  The default mode is set to rwxr-xr-x
	     (0755).  The specified mode may be either an octal or symbolic
```

That also explains the first error: without `-D` creating folders,
`install` writes a temporary file `INS@…` next to the target, in a folder
that isn't there.

How the other spellings fail, with `out/app` present:

```console
$ install -Dm600 token out/app/token; echo "exit $?"
exit 0
$ install -D -m 600 token out/app/token 2>&1 | head -1
install: target `out/app/token' is not a directory
$ install -D token out/app/token 2>&1 | head -1
usage: install [-bCcpSsUv] [-f flags] [-g group] [-m mode] [-o owner]
```

`-D -m 600` gives `-m` to `-D`, leaving `600 token out/app/token` — three
names, so the last must be a folder. `-D token` eats the source and leaves
one name, so usage. Those two at least fail. Only the glued form —
`-Dm644`, `-Dm600`, the one people copy — goes through with exit 0.

And `-Dm755` for a script looks right: 0755 is the default anyway. That's
why the bug hides until a config or a key goes through the same line.

## An existing file gets its mode replaced, umask doesn't help

`install` replaces the target, mode included. A token you had fixed to
`600` by hand goes back to `755` on the next run, and a strict umask
doesn't change that:

```console
$ chmod 600 out/app/token; stat -f '%Sp %N' out/app/token
-rw------- out/app/token
$ install -Dm600 token out/app/token; stat -f '%Sp %N' out/app/token
-rwxr-xr-x out/app/token
$ (umask 077; install -Dm600 token out/app/token; stat -f '%Sp %N' out/app/token)
-rwxr-xr-x out/app/token
```

## Fix: make the folder, then `install -m`

Save this as `setup-fixed.sh`:

```bash
#!/bin/bash
set -eu
dest=${1:?usage: setup-fixed.sh DEST}

# GNU `install -D -m MODE SRC DST` creates DST's parent folders.
# macOS install has no such -D: create the folder, then install -m.
put() {
  local mode=$1 src=$2 dst=$3
  install -d -- "$(dirname -- "$dst")"
  install -m "$mode" -- "$src" "$dst"
}

put 644 app.conf "$dest/app/app.conf"
put 600 token    "$dest/app/token"
echo "installed into $dest/app"
```

Over the wrong files from before — it puts the modes back:

```console
$ chmod +x setup-fixed.sh
$ ./setup-fixed.sh out; echo "exit $?"
installed into out/app
exit 0
$ stat -f '%Sp %N' out/app/*
-rw-r--r-- out/app/app.conf
-rw------- out/app/token
```

And into folders that don't exist yet:

```console
$ ./setup-fixed.sh new/nested; echo "exit $?"
installed into new/nested/app
exit 0
$ stat -f '%Sp %N' new new/nested new/nested/app new/nested/app/*
drwxr-xr-x new
drwxr-xr-x new/nested
drwxr-xr-x new/nested/app
-rw-r--r-- new/nested/app/app.conf
-rw------- new/nested/app/token
```

`install -d` makes the missing folders (like `mkdir -p`); with no `-m`
they get 0755 here. If you give it `-m`, only the last folder gets that
mode — the parents it creates stay 0755:

```console
$ install -d -m 700 a/b/c; stat -f '%Sp %N' a a/b a/b/c
drwxr-xr-x a
drwxr-xr-x a/b
drwx------ a/b/c
```

`install -d` and `install -m` exist in GNU install too, so the two-step
form should also work there — I only ran it on macOS.

## Find the lines to change

Search your scripts and Makefiles for `install` followed by an option word
that contains `D`:

```console
$ grep -nE '(^|[^[:alnum:]_-])install[[:space:]]+(.*[[:space:]])?-[[:alnum:]]*D' setup.sh setup-fixed.sh
setup.sh:4:install -Dm644 app.conf "$dest/app/app.conf"
setup.sh:5:install -Dm600 token "$dest/app/token"
setup-fixed.sh:5:# GNU `install -D -m MODE SRC DST` creates DST's parent folders.
setup-fixed.sh:6:# macOS install has no such -D: create the folder, then install -m.
```

It also finds comments (the last two lines); check the hits by eye. Use
`grep -rnE` with a folder name to search a whole tree.

Clean up:

```console
$ cd /
$ rm -r "${T:?}"
```

## Checklist

- macOS `install -D` takes a value (DESTDIR for `-M` metalogs). It does not
  create parent folders.
- `install -Dm644` / `-Dm600` = `-D m644`: no mode is set, the file gets
  0755 (`-rwxr-xr-x`), exit 0. An existing file's mode is replaced too;
  a strict umask (077 here) doesn't change it.
- Folder missing: `install: dir/INS@XXXXXX: No such file or directory`,
  exit 71.
- `-D -m 600` fails ("is not a directory"), `-D src dst` prints usage —
  only the glued form slips through.
- Fix: `install -d "$(dirname "$dst")"` then `install -m MODE src "$dst"`.
- `install -d -m MODE a/b/c` sets MODE on `c` only; new parents are 0755.
- After installing a secret, look at its mode: `stat -f '%Sp' file`.

Related: [macOS `mv: illegal option -- t`](/2026/11/macos-mv-illegal-option-t-xargs-mv-t-moves-nothing-exit-0/)
(`install` has no `-t` either: `install: illegal option -- t`, exit 64).

*Tested on 2026-11-29 on macOS 26.5.2 (Apple silicon) with
`/usr/bin/install` (file_cmds-479), `/bin/bash` 3.2.57 for the scripts and
`/usr/bin/grep`; console commands run by an interactive zsh 5.9
(`zsh -f -i`, commands fed on stdin) started with `env -i`,
`PATH=/usr/bin:/bin:/usr/sbin:/sbin` and `TZ=UTC`. Not tested: GNU
coreutils `install` (Linux or Homebrew `ginstall`), older macOS versions,
Intel Macs.*
