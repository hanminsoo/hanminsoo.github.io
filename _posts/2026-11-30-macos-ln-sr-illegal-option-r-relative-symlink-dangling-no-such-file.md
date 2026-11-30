---
title: "macOS `ln: illegal option -- r` — `ln -sr` links nothing and the script exits 0; plain `ln -s` makes a broken link: \"No such file or directory\""
description: >-
  macOS ln has no -r / --relative (GNU's "make the link relative to its own
  folder"), so `ln -sfr src dir/link` prints "ln: illegal option -- r" and
  a usage line, and a dotfiles script that loops over it still says
  "linked" and exits 0. Dropping the -r gives a link that `ls` shows and
  `cat` can't open, because a relative target is read from the link's
  folder, not from where you ran ln. Fix: compute the path with
  File::Spec->abs2rel on `pwd -P` paths, or cd into the link's folder
  first, and check `[ -e link ]` after linking.
tags: [macos, ln, symlink, shell, bash, bsd]
---

A dotfiles script from a Linux box, run on a Mac:

```console
$ sh link.sh home; echo "exit $?"
ln: illegal option -- r
usage: ln [-s [-F] | -L | -P] [-f | -i] [-hnv] source_file [target_file]
       ln [-s [-F] | -L | -P] [-f | -i] [-hnv] source_file ... target_dir
ln: illegal option -- r
usage: ln [-s [-F] | -L | -P] [-f | -i] [-hnv] source_file [target_file]
       ln [-s [-F] | -L | -P] [-f | -i] [-hnv] source_file ... target_dir
linked into home
exit 0
```

Two errors, then "linked into home" and exit 0. No link was made. Drop
the `-r`, and `ln` succeeds, but the
link it makes points at nothing:

```console
$ ln -sf dotfiles/config/zshrc home/.zshrc; echo "exit $?"
exit 0
$ cat home/.zshrc
cat: home/.zshrc: No such file or directory
```

## Reproduce

Everything runs in a scratch folder:

```console
$ T=$(mktemp -d)
$ cd "$T"
$ mkdir -p dotfiles/config home
$ echo 'export EDITOR=vi' > dotfiles/config/zshrc
$ echo '[user]' > dotfiles/config/gitconfig
```

Save this as `link.sh`. It uses GNU `ln -r` to link every file in a
folder into another folder with *relative* links, so the whole tree can
be moved or copied and the links still work:

```sh
#!/bin/sh
# usage: link.sh DEST
# link every file in dotfiles/config into DEST as a dotfile (relative links)
dest=$1
for f in dotfiles/config/*; do
  ln -sfr "$f" "$dest/.${f##*/}"
done
echo "linked into $dest"
```

```console
$ sh link.sh home; echo "exit $?"
ln: illegal option -- r
usage: ln [-s [-F] | -L | -P] [-f | -i] [-hnv] source_file [target_file]
       ln [-s [-F] | -L | -P] [-f | -i] [-hnv] source_file ... target_dir
ln: illegal option -- r
usage: ln [-s [-F] | -L | -P] [-f | -i] [-hnv] source_file [target_file]
       ln [-s [-F] | -L | -P] [-f | -i] [-hnv] source_file ... target_dir
linked into home
exit 0
$ ls -A home | wc -l
       0
```

Each `ln` exits 1, but the loop goes on, and the script's exit status is
that of its last command, the `echo`. With `sh -e` it stops at the first
`ln` instead:

```console
$ sh -e link.sh home; echo "exit $?"
ln: illegal option -- r
usage: ln [-s [-F] | -L | -P] [-f | -i] [-hnv] source_file [target_file]
       ln [-s [-F] | -L | -P] [-f | -i] [-hnv] source_file ... target_dir
exit 1
```

The long option fails the same way, and `-r` on its own too:

```console
$ ln --relative -s dotfiles/config/zshrc home/.zshrc; echo "exit $?"
ln: illegal option -- -
usage: ln [-s [-F] | -L | -P] [-f | -i] [-hnv] source_file [target_file]
       ln [-s [-F] | -L | -P] [-f | -i] [-hnv] source_file ... target_dir
exit 1
$ ln -s -r dotfiles/config/zshrc home/.zshrc; echo "exit $?"
ln: illegal option -- r
usage: ln [-s [-F] | -L | -P] [-f | -i] [-hnv] source_file [target_file]
       ln [-s [-F] | -L | -P] [-f | -i] [-hnv] source_file ... target_dir
exit 1
```

The options the usage line lists are `-s -F -L -P -f -i -h -n -v`; `-r`
is not among them. In GNU coreutils, `ln -r` / `--relative`
exists (from its documentation; I didn't run GNU ln for this post).

## Why plain `ln -s` makes a broken link

A symlink stores the text you give it, as is:

```console
$ ln -sf dotfiles/config/zshrc home/.zshrc
$ readlink home/.zshrc
dotfiles/config/zshrc
$ [ -L home/.zshrc ] && echo "is a link"
is a link
$ [ -e home/.zshrc ] || echo "target missing"
target missing
```

When something opens `home/.zshrc`, a relative target is read starting
from the folder the link is in, `home/`, so the system looks for
`home/dotfiles/config/zshrc`. That file doesn't exist. `ln -s` doesn't
check the target, so it exits 0 either way. What GNU `-r` does is rewrite
`dotfiles/config/zshrc` into `../dotfiles/config/zshrc` for you.

`stat` shows the link and the target text it stores; nothing there says
the target is missing:

```console
$ stat -f '%N -> %Y' home/.zshrc
home/.zshrc -> dotfiles/config/zshrc
```

## Fix 1: one link — cd into the link's folder

For one link, write the path as seen from the link's folder, and make the
link from there:

```console
$ (cd home && ln -sf ../dotfiles/config/zshrc .zshrc)
$ cat home/.zshrc
export EDITOR=vi
```

In the subshell, `ln` checks nothing either, but a path you can `ls` from
`home/` is a path the link can follow. Try `(cd home && ls ../dotfiles/config/zshrc)`
before linking.

## Fix 2: in a script — compute the relative path

macOS has no `realpath --relative-to` either (it says "illegal option").
Perl's `File::Spec->abs2rel` is in `/usr/bin/perl` on this Mac and does the
same job. Save as `link-fixed.sh`:

```sh
#!/bin/sh
# usage: link-fixed.sh DEST
# macOS ln has no -r: compute the relative path, then ln -s it.
dest=$1
base=$(cd "$dest" && pwd -P) || exit 1
for f in dotfiles/config/*; do
  src=$(cd "${f%/*}" && pwd -P)/${f##*/} || exit 1
  rel=$(perl -MFile::Spec -e 'print File::Spec->abs2rel($ARGV[0], $ARGV[1])' "$src" "$base") || exit 1
  link=$dest/.${f##*/}
  ln -sf "$rel" "$link" || exit 1
  [ -e "$link" ] || { echo "dangling: $link -> $rel" >&2; exit 1; }
done
echo "linked into $dest"
```

```console
$ sh link-fixed.sh home; echo "exit $?"
linked into home
exit 0
$ stat -f '%N -> %Y' home/.gitconfig home/.zshrc
home/.gitconfig -> ../dotfiles/config/gitconfig
home/.zshrc -> ../dotfiles/config/zshrc
$ cat home/.zshrc
export EDITOR=vi
```

Why `pwd -P` first: `abs2rel` only works on the text of the paths. It
doesn't look at the disk. If DEST is itself a symlink to a folder somewhere
else, the `..` in the link is followed from the *real* folder, and a
text-only answer is wrong. Make `h` a link to a deeper folder:

```console
$ mkdir -p deep/nest/home2
$ ln -s deep/nest/home2 h
$ perl -MFile::Spec -e 'print File::Spec->abs2rel($ARGV[0], $ARGV[1]), "\n"' dotfiles/config/zshrc h
../dotfiles/config/zshrc
$ ln -sf ../dotfiles/config/zshrc h/.zshrc
$ cat h/.zshrc
cat: h/.zshrc: No such file or directory
```

The link really lives in `deep/nest/home2/`, three levels down. The script
resolves both paths with `pwd -P` before calling `abs2rel`, so it gets
this right:

```console
$ sh link-fixed.sh h; echo "exit $?"
linked into h
exit 0
$ stat -f '%N -> %Y' deep/nest/home2/.zshrc
deep/nest/home2/.zshrc -> ../../../dotfiles/config/zshrc
$ cat h/.zshrc
export EDITOR=vi
```

The `[ -e "$link" ]` line is there for cases I didn't think of: if a link
comes out broken, the script says so and exits 1 instead of printing
"linked".

## Why not just an absolute path?

`ln -s "$PWD/dotfiles/config/zshrc" link` works on the spot. It breaks
when the tree moves, and a relative link moved with its tree keeps working:

```console
$ mkdir abs
$ ln -s "$PWD/dotfiles/config/zshrc" abs/.zshrc
$ cat abs/.zshrc
export EDITOR=vi
$ cd .. && mv "$T" "$T-moved" && cd "$T-moved"
$ cat home/.zshrc
export EDITOR=vi
$ cat abs/.zshrc
cat: abs/.zshrc: No such file or directory
```

If the tree never moves, an absolute link is fine. Then skip `abs2rel`.

## Finding broken links you already made

```console
$ find . -type l ! -exec test -e {} \; -print
./abs/.zshrc
```

`-type l` matches the link itself; `test -e` follows it, so the links
that fail it are the broken ones. Only the absolute link from the last
section is listed: the broken `h/.zshrc` was replaced by `link-fixed.sh`,
and `h` itself (a link to a folder) resolves.

Clean up:

```console
$ cd /
$ rm -r "${T:?}-moved"
```

## Checklist

- macOS `ln` has no `-r` / `--relative`: "ln: illegal option -- r" (or
  `-- -`), usage, exit 1, no link.
- In a loop without `set -e`, the script carries on and can exit 0.
- `ln -s REL link` stores REL as is; it's followed from the link's folder,
  not from where you ran `ln`. `ln -s` exits 0 even if the target isn't
  there.
- One link: `(cd linkdir && ln -s ../path/to/target name)`.
- In a script: `perl -MFile::Spec -e 'print File::Spec->abs2rel($ARGV[0], $ARGV[1])' TARGET LINKDIR`,
  on paths resolved with `pwd -P` first.
- After linking, check `[ -e "$link" ]`; find broken links with
  `find DIR -type l ! -exec test -e {} \; -print`.

Related: [macOS `realpath -m` illegal option](/2026/11/macos-realpath-m-illegal-option-cp-empty-path-copies-into-current-folder/)
(`--relative-to` is missing too) and [`ln -sf` to a directory makes the
link inside it](/2026/10/macos-ln-sf-symlink-to-directory-not-replaced-link-inside-ln-sfn/).

*Tested on 2026-11-30 on macOS 26.5.2 (Apple silicon) with `/bin/ln`
(file_cmds-479), `/bin/sh` (bash 3.2.57) for the scripts and
`/usr/bin/perl` 5.34.1; console commands run by zsh 5.9 (`zsh -f -i`,
commands fed on stdin) started with `env -i`,
`PATH=/usr/bin:/bin:/usr/sbin:/sbin`. Not tested: GNU coreutils `ln`
(Linux or Homebrew `gln`), older macOS versions, Intel Macs.*
