---
title: "Deleted files are still in the zip: `zip -r` updates the old archive (exit 0), and `-x` doesn't remove them"
description: >-
  Running zip -r again onto an existing .zip keeps entries for files you have
  deleted, and adding -x for a secret file leaves the copy that is already
  inside. Exit status 0. Use zip -FS with care, or build a new archive and
  rename it over the old one.
date: 2026-12-28
tags: [zip, unzip, macos, shell, exit-status, packaging]
---

You delete a file, run the same `zip -r` command again, and the file is still in
the zip. It comes back when someone unpacks it, including a `secret.env` you
removed on purpose. `zip` exits 0 and prints nothing about it, because when the
archive already exists it does not create a new one: it adds to and updates the
old one.

## Reproduce it

Start in a new scratch folder. Every file here is made up:

```console
$ cd "$(mktemp -d)"
$ mkdir site
$ echo "home" > site/index.html
$ echo "API_KEY=example" > site/secret.env
$ echo "old code" > site/old.js
$ zip -r site.zip site
  adding: site/ (stored 0%)
  adding: site/index.html (stored 0%)
  adding: site/secret.env (stored 0%)
  adding: site/old.js (stored 0%)
```

Now remove two files, add one, and pack again:

```console
$ rm site/secret.env site/old.js
$ echo "new code" > site/new.js
$ zip -r site.zip site; echo "exit $?"
updating: site/ (stored 0%)
updating: site/index.html (stored 0%)
  adding: site/new.js (stored 0%)
exit 0
$ unzip -Z1 site.zip
site/
site/index.html
site/secret.env
site/old.js
site/new.js
$ unzip -p site.zip site/secret.env
API_KEY=example
```

`unzip -Z1` lists the names in an archive, one per line. The output of `zip`
shows `updating` and `adding`, with no line for the two files that are gone.

`man zip` says so, in the description of `-FS`: "Normally when an archive is
updated, new files are added and changed files are updated but files that no
longer exist on the OS are not deleted from the archive."

## Adding `-x` does not remove it either

The natural reaction to finding a secret in the zip is to exclude it. With the
file back in the folder:

```console
$ echo "API_KEY=example" > site/secret.env
$ zip -r site.zip site -x '*.env'; echo "exit $?"
updating: site/ (stored 0%)
updating: site/index.html (stored 0%)
updating: site/new.js (stored 0%)
exit 0
$ unzip -Z1 site.zip
site/
site/index.html
site/secret.env
site/old.js
site/new.js
```

`-x` controls what this run reads from disk. The entry stored by an earlier run
stays. If an archive with a real key in it has already been shared, rebuilding
it does not take that copy back: replace the key.

Check the pattern too. `*.env` matches names that *end* in `.env`:

```console
$ mkdir envdemo
$ touch envdemo/.env envdemo/.env.local envdemo/prod.env.bak envdemo/app.environment.js
$ zip -q -r env1.zip envdemo -x '*.env'
$ unzip -Z1 env1.zip
envdemo/
envdemo/.env.local
envdemo/app.environment.js
envdemo/prod.env.bak
$ zip -q -r env2.zip envdemo -x '*.env*'
$ unzip -Z1 env2.zip
envdemo/
```

`*.env*` left out all three secret-looking files here, and also
`app.environment.js`. Read the list before you ship.

## Option 1: `-FS` (file sync)

`-FS` also deletes entries that this run would not put in the archive, including
the ones you exclude:

```console
$ zip -r -FS site.zip site -x '*.env'; echo "exit $?"
deleting: site/secret.env
deleting: site/old.js
exit 0
$ unzip -Z1 site.zip
site/
site/index.html
site/new.js
```

It has three catches.

**It deletes everything you did not name.** "Would not put in the archive" is
judged against the arguments of this run. Refreshing one file with `-FS` removes
all the others (shown here on a copy):

```console
$ cp site.zip copy.zip
$ zip -r -FS copy.zip site/new.js; echo "exit $?"
deleting: site/
deleting: site/index.html
exit 0
$ unzip -Z1 copy.zip
site/new.js
```

**It can keep old contents.** With `-FS`, a file is read again only if its size
or time differs from the entry. Here I force two different versions to have the
same size and time with `touch -t`:

```console
$ echo "v1" > site/index.html
$ touch -t 202601010000 site/index.html
$ zip -q -r -FS site.zip site -x '*.env'
$ echo "v2" > site/index.html
$ touch -t 202601010000 site/index.html
$ zip -r -FS site.zip site -x '*.env'; echo "exit $?"
Archive is current
exit 0
$ cat site/index.html
v2
$ unzip -p site.zip site/index.html
v1
```

It can happen without `touch`. I wrote `v1`, ran `zip -r -FS`, wrote `v2` and ran
it again, 20 times for each pause between the two runs: the archive kept `v1` 20
times with no pause, 9 times with a 1 second pause, and never with 2, 3 or 4
seconds.

**It deletes the files in a folder it cannot read.** If a subfolder loses its permissions, the
files stored from it are removed from the archive, and the exit status is still
0:

```console
$ mkdir site/sub
$ echo "a" > site/sub/a.txt
$ zip -q -r locked.zip site -x '*.env'
$ chmod 000 site/sub
$ zip -r -FS locked.zip site -x '*.env'; echo "exit $?"
deleting: site/sub/a.txt
exit 0
$ chmod 755 site/sub
$ rm site/sub/a.txt
$ rmdir site/sub
```

A single locked file behaved differently here: unchanged, `zip` said
`Archive is current` and kept the entry; changed and then locked, it warned,
exited 18 and the entry was gone.

## Option 2: build a new archive, then rename it

A new archive has no old entries to delete or compare against, so the first two
catches do not apply. Unreadable folders are still a problem, shown below. Save
this as `pack.sh`, in the folder that holds `site`:

```bash
#!/bin/sh
set -eu
tmp=$(mktemp -d ./pack.XXXXXX)
trap 'rm -rf "$tmp"' EXIT
zip -q -r "$tmp/site.zip" site -x '*.env'
mv -f "$tmp/site.zip" site.zip
```

The pattern is still `'*.env'`: a `.env.local` or `prod.env.bak` inside `site`
goes into the archive.

```console
$ sh pack.sh; echo "exit $?"
exit 0
$ unzip -Z1 site.zip
site/
site/index.html
site/new.js
$ unzip -p site.zip site/index.html
v2
```

The temporary folder is next to `site.zip`, and `zip` writes there first. If
`zip` exits with an error, `set -e` stops the script before `mv`, so the
previous archive is left as it was. For example, with the source folder missing:

```console
$ mv site site.away
$ sh pack.sh; echo "exit $?"

zip error: Nothing to do! (./pack.ZP87wl/site.zip)
exit 12
$ unzip -Z1 site.zip
site/
site/index.html
site/new.js
$ mv site.away site
```

(The six characters after `pack.` are random, so yours will differ.)

A file that cannot be read is an error too. `pack.sh` leaves the old archive
byte for byte the same. A direct `zip -r` also exits 18, but it has already
written an archive with the other files:

```console
$ echo "draft" > site/locked.txt
$ chmod 000 site/locked.txt
$ cp site.zip before.zip
$ sh pack.sh; echo "exit $?"
zip warning: Permission denied
exit 18
$ cmp before.zip site.zip && echo "unchanged"
unchanged
$ zip -q -r direct.zip site -x '*.env'; echo "exit $?"
zip warning: Permission denied
exit 18
$ unzip -Z1 direct.zip
site/
site/index.html
site/new.js
$ chmod 644 site/locked.txt
$ rm site/locked.txt
```

### The limit: a `chmod 000` folder is skipped with exit 0

A folder that cannot be read is different. With mode `000`, `zip` stores the
folder's name, leaves out what is inside, prints no warning and exits 0. So
`pack.sh` replaces a complete archive with an incomplete one:

```console
$ mkdir site/sub
$ echo "a" > site/sub/a.txt
$ sh pack.sh; echo "exit $?"
exit 0
$ unzip -Z1 site.zip
site/
site/index.html
site/sub/
site/sub/a.txt
site/new.js
$ chmod 000 site/sub
$ sh pack.sh; echo "exit $?"
exit 0
$ unzip -Z1 site.zip
site/
site/index.html
site/sub/
site/new.js
```

One guard that worked here is to list the whole tree with `ls -lARL` first.
`-L` follows symlinked folders, as `zip -r` does. `-A` includes names that
start with a dot: without it, `ls -R` does not go into a folder such as
`site/.hidden`, and the check passes while `zip` leaves its contents out.
`ls` exits 1 when it cannot list or look inside a folder, and `set -e` then
stops the script. This is `pack-checked.sh`:

```bash
#!/bin/sh
set -eu
ls -lARL site >/dev/null
tmp=$(mktemp -d ./pack.XXXXXX)
trap 'rm -rf "$tmp"' EXIT
zip -q -r "$tmp/site.zip" site -x '*.env'
mv -f "$tmp/site.zip" site.zip
```

As in `pack.sh`, `'*.env'` does not leave out `.env.local`.

With the folder readable it builds the full archive. With the folder locked
again it stops, and that archive stays:

```console
$ chmod 755 site/sub
$ sh pack-checked.sh; echo "exit $?"
exit 0
$ chmod 000 site/sub
$ sh pack-checked.sh; echo "exit $?"
ls: site/sub: Permission denied
exit 1
$ unzip -Z1 site.zip
site/
site/index.html
site/sub/
site/sub/a.txt
site/new.js
$ chmod 755 site/sub
$ rm site/sub/a.txt
$ rmdir site/sub
```

A hidden folder stops it too:

```console
$ mkdir site/.hidden
$ echo "a" > site/.hidden/a.txt
$ chmod 000 site/.hidden
$ sh pack-checked.sh; echo "exit $?"
ls: site/.hidden: Permission denied
exit 1
$ chmod 755 site/.hidden
$ rm site/.hidden/a.txt
$ rmdir site/.hidden
```

`ls -lARL` exited 1 here with a subfolder set to `000`, `111`, `444` and `644`,
both a normal one and a hidden one, also when the folder was reached through a
symlink. (`find site -ls` is not enough: it exited 0 for `444`.) This is not a
proof that the archive is complete; other causes of unreadable folders were not
tested.

The check can also stop a build that `zip` would accept. With one dangling
symlink in `site`, `ls` exited 1, while `pack.sh` exited 0 and left the link out
of the archive.

One side effect: `site.zip` is now a new file, so it gets new permissions. If
you had restricted the old one, that is lost. With `umask 022`:

```console
$ chmod 600 site.zip
$ sh pack.sh
$ stat -f %Sp site.zip
-rw-r--r--
```

Add `chmod 600 "$tmp/site.zip"` before the `mv` line if the archive must stay
private. `stat -f` is the macOS (BSD) form.

## Removing one entry by hand

To take a single file out of an existing archive, use `-d`. Here I first
build a second archive that includes the secret:

```console
$ zip -q -r one.zip site
$ zip -d one.zip site/secret.env; echo "exit $?"
deleting: site/secret.env
exit 0
$ unzip -Z1 one.zip
site/
site/index.html
site/new.js
```

## Checklist

- `zip -r out.zip dir` onto an existing `out.zip` updates it. Deleted files stay.
- `-x` does not remove an entry that is already in the archive.
- Check what you are about to ship: `unzip -Z1 out.zip`.
- For a release or upload, build a new archive and `mv` it into place.
- A new archive can still be incomplete: the contents of a `chmod 000` folder
  were skipped with exit 0. Check the tree first (`ls -lARL dir >/dev/null`)
  and read the list.
- `-x '*.env'` does not match `.env.local` or `prod.env.bak`.
- If you use `-FS`, pass the same paths and `-x` patterns every time, remember
  that equal size and time means "unchanged", and that files in a locked folder
  are deleted from the archive.
- A secret that was already shared has to be replaced, not just removed.

*Tested on macOS 26.5.2 (Apple silicon) with the system `/usr/bin/zip` (Zip 3.0,
with modifications by Apple) and `unzip`, in zsh 5.9 and `/bin/bash` 3.2.57.
Linux, Windows and other zip tools were not tested.*
