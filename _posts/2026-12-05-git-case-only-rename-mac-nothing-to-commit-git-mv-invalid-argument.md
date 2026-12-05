---
title: "Git ignores a case-only rename on Mac: `mv Readme.md README.md` gives \"nothing to commit\", and `git mv Docs docs` fails with \"Invalid argument\""
description: >-
  On a Mac (case-insensitive APFS) git init and git clone set
  core.ignorecase=true. Rename Readme.md to README.md (or Docs/ to docs/)
  with mv or Finder and git status is empty, git commit -am says "nothing to
  commit" (exit 1), and HEAD keeps the old name, so a case-sensitive clone
  (Linux CI, a case-sensitive volume) has no README.md. git mv works for a
  file, even after the mv, but for a folder it fails with "fatal: renaming
  'Docs' failed: Invalid argument"; rename through a temporary name. Do not
  set core.ignorecase=false: git add -A then commits both Readme.md and
  README.md. A short script lists tracked paths whose case differs from disk.
tags: [git, macos, apfs, case-sensitivity, shell]
---

You rename `Readme.md` to `README.md` on a Mac, in Finder or with `mv`, and
git doesn't notice:

```console
$ mv Readme.md README.md
$ mv Docs docs
$ ls
README.md
docs
$ git status --short
$ git commit -am 'Rename to README.md and docs/'; echo "exit $?"
On branch master
nothing to commit, working tree clean
exit 1
```

Your Mac shows the new names. The repository still has the old ones. A
case-sensitive checkout has no `README.md` and no `docs/`. Linux CI, a
server or a case-sensitive volume all do that kind of checkout. A link to
`README.md` or an `import` from `docs/` then works on your Mac and fails
everywhere else.

`git mv` fixes the file. For the folder it fails with `Invalid argument`.
This post covers both, plus a setting you should leave alone.

## Reproduce

In a scratch folder:

```console
$ T=$(mktemp -d)
$ cd "$T"
$ git init -q demo
$ cd demo
$ git config core.ignorecase
true
$ echo '# demo' > Readme.md
$ mkdir Docs && echo 'guide' > Docs/guide.md
$ git add . && git commit -qm init
$ mv Readme.md README.md
$ mv Docs docs
$ ls
README.md
docs
$ git status --short
$ git commit -am 'Rename to README.md and docs/'; echo "exit $?"
On branch master
nothing to commit, working tree clean
exit 1
$ git ls-tree -r --name-only HEAD
Docs/guide.md
Readme.md
$ git show HEAD:README.md
fatal: path 'README.md' exists on disk, but not in 'HEAD'
```

`git init` checks whether the folder is case-sensitive. It is not (the
default APFS on a Mac), so git sets `core.ignorecase=true`. `git clone`
does the same check. With that setting, git looks up `README.md` on disk,
finds the file it knows as `Readme.md`, and sees no change. The new
spelling never gets into the index.

## What a case-sensitive checkout sees

You can test this without a Linux machine. Make a small case-sensitive
disk image (no `sudo` needed) and clone into it:

```console
$ hdiutil create -quiet -size 50m -fs 'Case-sensitive APFS' -volname cs "$T/cs.dmg"
$ hdiutil attach -quiet -nobrowse -mountpoint "$T/cs" "$T/cs.dmg"
$ git clone -q "$T/demo" "$T/cs/ci"
$ ls "$T/cs/ci"
Docs
Readme.md
$ (cd "$T/cs/ci" && cat README.md)
cat: README.md: No such file or directory
```

That clone gets the names from the commit, not the ones your Mac shows.

## Find the paths that differ

`git status` can't show these, so compare the index with the disk yourself.
Save this as `$T/casecheck.sh`. For real use, put it anywhere on your
`PATH`:

```sh
#!/bin/sh
# casecheck.sh: list tracked paths whose case differs from the name on disk
top=$(git rev-parse --show-toplevel) || exit 2
cd "$top" || exit 2
{
  find . -path ./.git -prune -o -print | sed 's|^\./||'
  echo '//index//'
  git -c core.quotepath=off ls-files
} | awk '
  $0 == "//index//" { idx = 1; next }
  !idx { disk[$0] = 1; low[tolower($0)] = $0; next }
  !($0 in disk) && (tolower($0) in low) {
    print "case differs: " $0 " (on disk: " low[tolower($0)] ")"; bad = 1
  }
  END { exit bad }'
```

It lists every path on disk, then every tracked path. It reports a tracked
path when that exact spelling isn't on disk but a different-case spelling
is. Exit 1 means it found some, 0 means none, 2 means not a git repository.
(`//index//` can't be a real path, so it safely marks where the disk list
ends.) Tracked files you deleted are not reported. They have no spelling on
disk in any case.

```console
$ chmod +x "$T/casecheck.sh"
$ "$T/casecheck.sh"; echo "exit $?"
case differs: Docs/guide.md (on disk: docs/guide.md)
case differs: Readme.md (on disk: README.md)
exit 1
```

## Fix a file: `git mv`

`git mv` writes the new name into the index. It works even if you already
renamed the file on disk, which is the usual case when you only notice later:

```console
$ git mv Readme.md README.md
$ git status --short
R  Readme.md -> README.md
```

## Fix a folder: rename it twice

The same command on a folder fails:

```console
$ git mv Docs docs
fatal: renaming 'Docs' failed: Invalid argument
```

It fails the same way whether or not the folder was already renamed on disk.
I tried both with Apple Git 2.30.1 and Homebrew git 2.32.0. Go through a
temporary name instead:

```console
$ git mv Docs docs.tmp && git mv docs.tmp docs
$ git status --short
R  Readme.md -> README.md
R  Docs/guide.md -> docs/guide.md
$ git commit -qm 'Rename to README.md and docs/'
$ git ls-tree -r --name-only HEAD
README.md
docs/guide.md
$ "$T/casecheck.sh"; echo "exit $?"
exit 0
```

And the case-sensitive clone now gets the new names:

```console
$ git -C "$T/cs/ci" pull -q
$ ls "$T/cs/ci"
README.md
docs
$ (cd "$T/cs/ci" && cat README.md)
# demo
```

## Don't set `core.ignorecase false`

A common answer online is to turn the setting off. On a case-insensitive
disk that gives you a second problem:

```console
$ cd "$T"
$ git init -q demo2
$ cd demo2
$ echo '# demo' > Readme.md
$ git add . && git commit -qm init
$ mv Readme.md README.md
$ git config core.ignorecase false
$ git status --short
?? README.md
$ git add -A && git commit -qm 'Rename to README.md'
$ git config core.ignorecase true
$ git ls-tree --name-only HEAD
README.md
Readme.md
$ git status --short
```

Git saw `README.md` as a new file. The old `Readme.md` didn't show up as
deleted, because looking it up on this disk still finds the file. The commit
now has **both** names. Your Mac shows one file and `git status` is clean.
A case-sensitive checkout gets two:

```console
$ git clone -q "$T/demo2" "$T/cs/ci2"
$ ls "$T/cs/ci2"
README.md
Readme.md
```

`casecheck.sh` catches this one too. To get out, remove the old name from
the index only. `--cached` leaves the file on disk alone:

```console
$ "$T/casecheck.sh"; echo "exit $?"
case differs: Readme.md (on disk: README.md)
exit 1
$ git rm -q --cached Readme.md
$ git status --short
D  Readme.md
$ git commit -qm 'Remove old Readme.md'
$ git ls-tree --name-only HEAD
README.md
$ ls
README.md
$ "$T/casecheck.sh"; echo "exit $?"
exit 0
```

## Clean up

Detach the disk image before deleting the folder:

```console
$ cd /
$ hdiutil detach -quiet "$T/cs"
$ rm -rf "${T:?}"
```

## Checklist

- On a Mac, `git init` and `git clone` set `core.ignorecase=true`. A
  case-only rename made with Finder or `mv` doesn't show in `git status`.
  `git commit -am` says "nothing to commit" and exits 1.
- `git ls-tree -r --name-only HEAD` shows what other machines will get.
  `git show HEAD:NEWNAME` fails with "exists on disk, but not in 'HEAD'".
- File: `git mv Old new`. It works before or after the rename on disk.
- Folder: `git mv Docs docs` fails with "Invalid argument". Use
  `git mv Docs docs.tmp && git mv docs.tmp docs`.
- Leave `core.ignorecase` alone. Set to `false`, `git add -A` commits both
  spellings. If that already happened: `git rm --cached Oldname`.
- To check before you push, run `casecheck.sh` or clone into a
  case-sensitive disk image (`hdiutil create -fs 'Case-sensitive APFS'`).

Related: [GitHub Pages build succeeds but the new Jekyll post is 404 (future date in UTC)](/2026/10/jekyll-github-pages-new-post-404-future-date-utc/).

*Tested on 2026-12-05 on macOS 26.5.2 (Apple silicon), APFS
case-insensitive boot volume, with `/usr/bin/git` 2.30.1 (Apple Git-130)
for the console session. The whole session was replayed with Homebrew git
2.32.0 too and the output was the same. Console commands ran in an interactive zsh 5.9 (`zsh -f -i`) started
with `env -i`, `PATH=/usr/bin:/bin:/usr/sbin:/sbin`, `LC_ALL=C` and
`GIT_AUTHOR_*`/`GIT_COMMITTER_*` set. `casecheck.sh` ran under `/bin/sh`
with `/usr/bin/awk`. Not tested: Linux or a real CI runner (the
case-sensitive disk image stands in), GitHub's web view, non-ASCII file
names (`tolower` in awk only folds ASCII), submodules, Windows, git 2.33 or
newer.*
