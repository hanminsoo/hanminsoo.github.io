---
title: "macOS `cp: illegal option -- u` — a `cp -u` backup copies nothing and the script still exits 0"
description: >-
  macOS cp has no -u / --update. A Linux backup line like
  `cp -u notes/*.txt backup/` prints "cp: illegal option -- u" and the usage
  text, exits 64, copies no file, and a script that echoes "backup done"
  after it exits 0. `cp -n` is not a replacement: it never overwrites, so an
  edited note stays old in the backup, and on this Mac it exits 1 whenever
  it skips a file. Working replacements: `rsync -a --update` (openrsync on
  macOS), or a loop with `[ "$f" -nt "$d" ]` and `cp -p`. Both miss an edit
  made in the same second as the last copy (bash 3.2 `-nt` compares whole
  seconds; openrsync -a stores whole-second times); `rsync --checksum` or
  zsh's `-nt` catch it.
tags: [macos, cp, rsync, backup, shell, bash, bsd]
---

A note-backup script copied from a Linux box, run on a Mac:

```console
$ ./backup-linux.sh; echo "exit $?"
cp: illegal option -- u
usage: cp [-R [-H | -L | -P]] [-fi | -n] [-aclpSsvXx] source_file target_file
       cp [-R [-H | -L | -P]] [-fi | -n] [-aclpSsvXx] source_file ... target_directory
backup done
exit 0
$ ls backup
$
```

The script said "backup done" and exited 0. `backup/` is empty. From a
scheduled job whose stderr goes to a log nobody reads, it looks like a
backup that works.

## Reproduce

Everything runs in a scratch folder:

```console
$ T=$(mktemp -d)
$ cd "$T"
$ mkdir notes backup
$ echo "v1" > notes/a.txt
$ echo "v1" > notes/b.txt
```

Save this as `backup-linux.sh`. GNU `cp -u` copies a file only when the
copy is missing or older than the source (per the GNU manual; I have not
run GNU `cp` for this post):

```bash
#!/bin/bash
# copy notes that are new or changed since the last backup
cp -u notes/*.txt backup/
echo "backup done"
```

```console
$ chmod +x backup-linux.sh
$ ./backup-linux.sh; echo "exit $?"
cp: illegal option -- u
usage: cp [-R [-H | -L | -P]] [-fi | -n] [-aclpSsvXx] source_file target_file
       cp [-R [-H | -L | -P]] [-fi | -n] [-aclpSsvXx] source_file ... target_directory
backup done
exit 0
$ ls backup
$
```

`cp` itself exits 64 (`EX_USAGE`), for the short and the long form:

```console
$ cp -u notes/a.txt backup/; echo "exit $?"
cp: illegal option -- u
usage: cp [-R [-H | -L | -P]] [-fi | -n] [-aclpSsvXx] source_file target_file
       cp [-R [-H | -L | -P]] [-fi | -n] [-aclpSsvXx] source_file ... target_directory
exit 64
$ cp --update notes/a.txt backup/; echo "exit $?"
cp: illegal option -- -
usage: cp [-R [-H | -L | -P]] [-fi | -n] [-aclpSsvXx] source_file target_file
       cp [-R [-H | -L | -P]] [-fi | -n] [-aclpSsvXx] source_file ... target_directory
exit 64
```

The script hides it because nothing checks that 64, and a script's exit
status is its last command's — here `echo`. With `bash -e` the script
stops at `cp` and the 64 comes through:

```console
$ bash -e ./backup-linux.sh; echo "exit $?"
cp: illegal option -- u
usage: cp [-R [-H | -L | -P]] [-fi | -n] [-aclpSsvXx] source_file target_file
       cp [-R [-H | -L | -P]] [-fi | -n] [-aclpSsvXx] source_file ... target_directory
exit 64
```

The usage line lists what macOS `cp` does take: `-n` is there, `-u` is not.

## `cp -n` is not the same thing

`-n` looks close ("Do not overwrite an existing file", says `man cp`), and
the first run works:

```console
$ cp -n notes/*.txt backup/; echo "exit $?"
exit 0
$ cat backup/a.txt
v1
```

Now edit a note and run it again:

```console
$ sleep 1
$ echo "v2" > notes/a.txt
$ cp -n notes/*.txt backup/; echo "exit $?"
exit 1
$ cat backup/a.txt
v1
$ cp -nv notes/*.txt backup/; echo "exit $?"
backup/a.txt not overwritten
backup/b.txt not overwritten
exit 1
```

Two problems:

- The edited note is never copied again. `-u` means "overwrite if newer";
  `-n` means "never overwrite". The backup keeps the first version forever.
- On this Mac, `cp -n` exits 1 as soon as it skips a file, with no message
  unless you add `-v`. The man page doesn't mention it; I only saw it. Under
  `set -e`, or with `|| exit 1`, every run after the first one fails.

## Fix 1: `rsync -a --update`

macOS ships `rsync` (on this Mac `/usr/bin/rsync` is openrsync, "rsync
version 2.6.9 compatible"), and its `-u` / `--update` is the `cp -u` rule:
"Skip existing files on the destination that have a modification time
newer than the source file." To show the "skip newer" side, edit the backup
copy of `b.txt` so it is newer than the source:

```console
$ sleep 1
$ echo "edited in backup" > backup/b.txt
$ rsync -a --update -v notes/ backup/; echo "exit $?"
Transfer starting: 3 files
Skip newer 'b.txt'
a.txt

sent 182 bytes  received 42 bytes  72258 bytes/sec
total size is 6  speedup is 0.03
exit 0
$ head backup/*.txt
==> backup/a.txt <==
v2

==> backup/b.txt <==
edited in backup
```

`a.txt` (edited in `notes/`) was copied; `b.txt` (newer in `backup/`) was
left alone. (In other runs a `./` line also showed up above `a.txt`; the
byte counts vary.) Keep the trailing slash on `notes/`: it means "the
contents of notes", not a `notes` folder inside `backup/`.

`rsync -a notes/ backup/` copies the whole folder, subfolders included. To
copy only the top-level `*.txt`, like the `cp` line did:

```console
$ mkdir notes/drafts; echo x > notes/drafts/d.md; echo x > notes/todo.md
$ rsync -a --update --include="*.txt" --exclude="*" -v notes/ backup/
Transfer starting: 3 files
Skip newer 'b.txt'
./

sent 139 bytes  received 26 bytes  150000 bytes/sec
total size is 6  speedup is 0.04
$ ls -R backup
a.txt
b.txt
```

`todo.md` and `drafts/` were not copied.

## Fix 2: a loop with `-nt` and `cp -p`

No `rsync`, or you want the rule in plain sight. Save this as `backup.sh`:

```bash
#!/bin/bash
# Copy notes/*.txt into backup/ when the copy is missing or older.
# macOS cp has no -u, so compare modification times with -nt.
src=notes
dest=backup

mkdir -p "$dest" || exit 1
status=0
for f in "$src"/*.txt; do
  [ -e "$f" ] || continue
  d="$dest/${f##*/}"
  if [ ! -e "$d" ] || [ "$f" -nt "$d" ]; then
    cp -p "$f" "$d" && echo "copied $f" || status=1
  fi
done
[ "$status" -eq 0 ] || { echo "backup failed" >&2; exit 1; }
echo "backup done"
```

- `-nt` is "True if file1 is newer (according to modification date) than
  file2, or if file1 exists and file2 does not" (`man bash`); the
  `[ ! -e "$d" ]` just says it out loud.
- `cp -p` gives the copy the source's modification time, so the next run
  sees them as equal and skips the file.
- `[ -e "$f" ] || continue` covers an empty `notes/`, where bash leaves
  the pattern `notes/*.txt` as it is.
- A failed `cp` sets `status=1`, the loop carries on with the other files,
  and the script ends with exit 1.

Start from an empty backup:

```console
$ chmod +x backup.sh
$ rm -r backup
$ ./backup.sh; echo "exit $?"
copied notes/a.txt
copied notes/b.txt
backup done
exit 0
$ ./backup.sh; echo "exit $?"
backup done
exit 0
$ sleep 1
$ echo "v3" > notes/b.txt
$ ./backup.sh; echo "exit $?"
copied notes/b.txt
backup done
exit 0
$ cat backup/b.txt
v3
```

Make a copy fail — a new note and a backup folder you can't write to:

```console
$ echo "new" > notes/c.txt
$ chmod 555 backup
$ ./backup.sh; echo "exit $?"
cp: backup/c.txt: Permission denied
backup failed
exit 1
$ chmod 755 backup
$ ./backup.sh; echo "exit $?"
copied notes/c.txt
backup done
exit 0
```

(`chmod 555` on the folder stops new files only. Overwriting a file that is
already there still works, because that writes to the file, not the folder.)

## Both fixes miss an edit made in the same second

(That is what the `sleep 1` lines above are for.) Here it is on purpose,
with `touch -d` setting fractional times: the backup copy at 10:00:00.2,
the edited note at 10:00:00.7, same size, different text:

```console
$ mkdir same-second same-second/notes same-second/backup
$ cp backup.sh same-second/
$ cd same-second
$ echo "v5" > backup/a.txt
$ echo "v6" > notes/a.txt
$ touch -d 2026-12-01T10:00:00.2 backup/a.txt
$ touch -d 2026-12-01T10:00:00.7 notes/a.txt
$ stat -f "%N %Fm" notes/a.txt backup/a.txt
notes/a.txt 1796086800.700000000
backup/a.txt 1796086800.200000000
$ [ notes/a.txt -nt backup/a.txt ] && echo newer || echo "not newer"
not newer
$ zsh -c '[ notes/a.txt -nt backup/a.txt ] && echo newer || echo "not newer"'
newer
$ ./backup.sh
backup done
$ cat backup/a.txt
v5
```

(The epoch numbers depend on your time zone.) The
note is half a second newer, but `/bin/bash` 3.2 compares whole
seconds here; zsh 5.9 sees the difference.

`rsync` skips it too. The size is the same and the times match to the
second, and without `--checksum` that was enough for it to leave the file
alone. With `--checksum` it compares contents and copies:

```console
$ rsync -a --update -v notes/ backup/
Transfer starting: 2 files

sent 103 bytes  received 20 bytes  111818 bytes/sec
total size is 3  speedup is 0.02
$ cat backup/a.txt
v5
$ rsync -a --update --checksum -v notes/ backup/
Transfer starting: 2 files
a.txt

sent 168 bytes  received 42 bytes  99999 bytes/sec
total size is 3  speedup is 0.01
$ cat backup/a.txt
v6
$ cd ..
```

It is not only a `touch` trick. In a real run on this Mac, a note written
right after `rsync -a` copied it (same second, same size) stayed old, and
the copy's time had been stored without the fraction
(`stat -f "%N %Fm"` from that run):

```text
notes/a.txt 1796087025.206670870
backup/a.txt 1796087025.000000000
```

For a backup that runs every hour this rarely matters: the next edit in a
later second is copied. If it does matter, add `--checksum` (reads every
file on both sides each run) or compare contents in the loop.

Clean up:

```console
$ cd /
$ rm -r "${T:?}"
```

## Checklist

- macOS `cp` has no `-u` / `--update`: "illegal option -- u" (or `-- -`),
  nothing copied, exit 64.
- A script that doesn't check that line, or ends with `echo`, still exits
  0. Use `set -e` or `|| exit 1` on the copy line.
- Don't swap in `cp -n`: it never updates a changed file, and on this Mac
  it exits 1 whenever it skips one.
- `rsync -a --update src/ dest/` is the closest replacement; add
  `--include="*.txt" --exclude="*"` to copy only some files.
- Without rsync: `[ ! -e "$d" ] || [ "$f" -nt "$d" ]` then `cp -p`.
- An edit within the same second as the last copy can be missed (bash 3.2
  `-nt`, rsync without `--checksum` when the size is unchanged).
  `rsync --checksum` catches it.

Related: [macOS `mv: illegal option -- t`](/2026/11/macos-mv-illegal-option-t-xargs-mv-t-moves-nothing-exit-0/)
and [macOS `cp -R folder/` copies the contents, not the folder](/2026/10/macos-cp-r-trailing-slash-copies-contents-not-folder/).

*Tested on 2026-12-01 on macOS 26.5.2 (Apple silicon, APFS) with `/bin/cp`
(file_cmds-479), `/usr/bin/rsync` (openrsync, protocol 29), `/bin/bash`
3.2.57, zsh 5.9, in `env -i` with `PATH=/usr/bin:/bin:/usr/sbin:/sbin`.
Not tested: GNU coreutils `cp` (Linux or Homebrew), Homebrew rsync 3.x,
network or non-APFS file systems, older macOS versions.*
