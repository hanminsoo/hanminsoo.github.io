---
title: "SQLite backup with cp is missing rows or says \"no such table\" (WAL mode, cp exits 0)"
description: "Use .backup, VACUUM INTO or Connection.backup(), not cp. A cp of a WAL-mode SQLite database can say 'no such table' or miss rows while integrity_check says ok."
tags: [sqlite, macos, python, backup]
---

You back up a SQLite database with `cp app.db backup.db`. `cp` exits 0. Later you open the
backup and get `Error: in prepare, no such table: orders`, or the table is there but the
newest rows are not. If the database is in WAL mode (`PRAGMA journal_mode` prints `wal`),
committed data can live in a second file, `app.db-wal`, and you did not copy it.

**Fix:** use `sqlite3 app.db ".backup backup.db"` instead of `cp`. Check the source name, and
know that `.backup` overwrites the destination; both matter, as shown below.

I reproduced this on a Mac with a small test database. Start in a new, empty folder, to keep
these test files away from your real ones:

```console
$ cd "$(mktemp -d)"
```

Save the files from this post in that folder: `app.py` below, then `sqlite-backup.py`,
`restore.sh` and `crash.py` further down. The test databases go into subfolders.

## Reproduce it

`app.py` stands in for a running app. It commits one row at a time and then keeps the
connection open (give it `close` to make it exit cleanly instead):

```python
import sqlite3, sys, time

db = sqlite3.connect("app.db")
db.execute("PRAGMA journal_mode=WAL")
db.execute("CREATE TABLE orders(id INTEGER PRIMARY KEY, item TEXT)")
for i in range(int(sys.argv[1])):
    db.execute("INSERT INTO orders(item) VALUES (?)", ("item-%d" % i,))
    db.commit()
print(sys.argv[1], "rows committed", flush=True)
if "close" in sys.argv:
    db.close()
else:
    time.sleep(600)
```

Start it with 500 rows, then copy the database while it is still running. (Job-control
messages from the shell are left out of the output here and below.)

```console
$ mkdir one && cd one
$ python3 ../app.py 500 > app.log & app=$!
$ while kill -0 $app 2>/dev/null && ! grep -q committed app.log; do sleep 1; done; cat app.log
500 rows committed
$ stat -f '%z %N' app.db app.db-wal
4096 app.db
2080632 app.db-wal
$ cp app.db backup.db; echo "cp exit $?"
cp exit 0
$ sqlite3 backup.db 'SELECT count(*) FROM orders'
Error: in prepare, no such table: orders
$ sqlite3 app.db 'SELECT count(*) FROM orders'
500
$ kill $app; wait $app
$ stat -f '%z %N' app.db app.db-wal
4096 app.db
2080632 app.db-wal
```

The main file is a single 4096-byte page. The table and all 500 rows were still in the WAL.

With more rows it is harder to notice. SQLite moves WAL content into the main file from
time to time (a checkpoint), so the copy has the table and *most* of the rows:

```console
$ mkdir ../two && cd ../two
$ python3 ../app.py 2000 > app.log & app=$!
$ while kill -0 $app 2>/dev/null && ! grep -q committed app.log; do sleep 1; done; cat app.log
2000 rows committed
$ cp app.db backup.db; echo "cp exit $?"
cp exit 0
$ sqlite3 backup.db 'SELECT count(*), max(id) FROM orders'
1983|1983
$ sqlite3 backup.db 'PRAGMA integrity_check'
ok
$ kill $app; wait $app
```

17 rows are missing from the copy and `integrity_check` says `ok`. In this run the copy was a valid, older
database, so checking that the backup opens and passes that check would not have caught it.

## Why a test of your backup can pass

If the app closes its connection before you copy, the same `cp` works:

```console
$ mkdir ../three && cd ../three
$ python3 ../app.py 500 close
500 rows committed
$ stat -f '%z %N' app.db app.db-wal
16384 app.db
0 app.db-wal
$ cp app.db backup.db; sqlite3 backup.db 'SELECT count(*) FROM orders'
500
```

Closing the last connection checkpointed the WAL into `app.db`. (The empty `-wal` file
staying behind is what the system SQLite on this Mac did; other builds may delete it.)
So a backup tried with the app stopped does not show that one taken while it runs is complete.
An app that was killed is not the same as one that closed: in the first example the WAL was
still there, at full size, after `kill`.

If you are looking at a short backup right now and the original machine still has
`app.db-wal`, do not delete that file. The missing rows may be in it.

Copying `app.db`, `app.db-wal` and `app.db-shm` together is not the fix I would use. Three
separate copies are taken at three different moments, and SQLite's documentation lists
copying during a transaction under [ways to corrupt a database](https://sqlite.org/howtocorrupt.html).
I did not try to reproduce that.

## Fix: let SQLite make the copy

Both of these read through SQLite, so they include what is in the WAL. The app is running
again, with 500 rows as in the first example:

```console
$ mkdir ../four && cd ../four
$ python3 ../app.py 500 > app.log & app=$!
$ while kill -0 $app 2>/dev/null && ! grep -q committed app.log; do sleep 1; done; cat app.log
500 rows committed
$ sqlite3 app.db ".backup good.db"; echo "exit $?"
exit 0
$ sqlite3 good.db 'SELECT count(*) FROM orders'
500
$ sqlite3 app.db "VACUUM INTO 'vacuumed.db'"; echo "exit $?"
exit 0
$ sqlite3 vacuumed.db 'SELECT count(*) FROM orders'
500
$ sqlite3 app.db "VACUUM INTO 'vacuumed.db'"; echo "exit $?"
Error: stepping, output file already exists
exit 1
```

SQLite's [VACUUM documentation](https://sqlite.org/lang_vacuum.html) says that if
`VACUUM INTO` is interrupted by an unplanned shutdown or power loss, the output database
might be incomplete and corrupt.

The one-liners have a trap of their own. `sqlite3` creates a database that does not exist, so
a typo in the **source** name backs up an empty database, exits 0, and `.backup` writes it
over your good backup:

```console
$ sqlite3 ap.db ".backup good.db"; echo "exit $?"
exit 0
$ sqlite3 good.db 'SELECT count(*) FROM orders'
Error: in prepare, no such table: orders
```

`VACUUM INTO` refused the existing file above, but the same typo with a new output name also
exits 0 and gives you an empty database:

```console
$ sqlite3 ap2.db "VACUUM INTO 'from-typo.db'"; echo "exit $?"
exit 0
$ sqlite3 from-typo.db 'SELECT count(*) FROM orders'
Error: in prepare, no such table: orders
```

## A backup script that refuses those cases

`sqlite-backup.py` uses
[`Connection.backup()`](https://docs.python.org/3/library/sqlite3.html#sqlite3.Connection.backup):

```python
#!/usr/bin/env python3
"""Usage: sqlite-backup.py SOURCE.db NEW-BACKUP.db  (never overwrites)"""
import os, pathlib, shutil, sqlite3, sys, tempfile

def main(src, dest):
    for name in (dest, dest + "-wal", dest + "-shm", dest + "-journal"):
        if os.path.lexists(name):
            sys.exit("refusing: %s already exists" % name)
    # mode=rw (not rwc): a mistyped path is an error, not a new empty database
    uri = pathlib.Path(src).resolve().as_uri() + "?mode=rw"
    source = sqlite3.connect(uri, uri=True)
    folder = os.path.dirname(os.path.abspath(dest))
    with tempfile.TemporaryDirectory(prefix=".backup-", dir=folder) as work:
        tmp = os.path.join(work, "copy.db")
        copy = sqlite3.connect(tmp)
        source.backup(copy)
        copy.execute("PRAGMA journal_mode=DELETE")  # one self-contained file
        check = copy.execute("PRAGMA integrity_check").fetchone()[0]
        names = [r[0] for r in copy.execute(
            "SELECT name FROM sqlite_master WHERE type='table'")]
        if check != "ok" or not names:
            sys.exit("bad backup: integrity_check=%s, tables=%d" % (check, len(names)))
        for name in names:
            quoted = '"%s"' % name.replace('"', '""')
            rows = copy.execute("SELECT count(*) FROM " + quoted).fetchone()[0]
            print("%s: %d rows" % (name, rows), flush=True)
        copy.close()
        shutil.copymode(src, tmp)  # a private database stays private
        try:
            os.link(tmp, dest)  # fails if dest appeared meanwhile
        except OSError as e:
            sys.exit("backup failed: cannot hard-link to %s (%s)" % (dest, e.strerror))
    source.close()
    print("saved " + dest)

if __name__ == "__main__":
    if len(sys.argv) != 3:
        sys.exit(__doc__)
    try:
        main(sys.argv[1], sys.argv[2])
    except (sqlite3.Error, OSError) as e:
        sys.exit("backup failed: %s" % e)
```

With the app from the last step still running:

```console
$ chmod 600 app.db
$ python3 ../sqlite-backup.py app.db nightly.db; echo "exit $?"
orders: 500 rows
saved nightly.db
exit 0
$ stat -f '%Sp %N' nightly.db
-rw------- nightly.db
$ python3 ../sqlite-backup.py app.db nightly.db; echo "exit $?"
refusing: nightly.db already exists
exit 1
$ python3 ../sqlite-backup.py ap3.db other.db; echo "exit $?"
backup failed: unable to open database file
exit 1
$ python3 ../sqlite-backup.py ap.db other.db; echo "exit $?"
bad backup: integrity_check=ok, tables=0
exit 1
$ ls ap3.db other.db
ls: ap3.db: No such file or directory
ls: other.db: No such file or directory
```

(`ap.db` is the empty file the typo above left behind.)

What to know before you use it:

- It takes a **new** file name each time, for example one with the date in it. Old backups
  are never replaced, so delete old ones yourself.
- `mode=rw` does not create a missing database (the `ap3.db` line above).
- The row counts are for you to compare with what you expect. The script cannot know how many
  rows you should have. It also cannot tell that a source was already a short `cp` copy.
- A database with no tables is treated as a failure.
- The script sets no overall time limit of its own. I did not cover what it does while another
  program holds a lock on the source.
- I did not test a `kill -9` of this script or power loss during its run, very large databases, or a source
  on a network volume.

### A destination without hard links

The last step is a hard link, which an ExFAT volume refused. I used a disk image in place of
a USB stick. The app from above is still running:

```console
$ hdiutil create -quiet -size 10m -fs ExFAT -volname USBTEST usb.dmg
$ mkdir usb && hdiutil attach -quiet -nobrowse -mountpoint "$PWD/usb" usb.dmg
$ python3 ../sqlite-backup.py app.db usb/nightly.db; echo "exit $?"
orders: 500 rows
backup failed: cannot hard-link to usb/nightly.db (Operation not supported)
exit 1
$ find usb -name '*.db' -o -name '.backup-*'
$ cp -n nightly.db usb/nightly.db; echo "exit $?"
exit 0
$ sqlite3 usb/nightly.db 'SELECT count(*) FROM orders'
500
$ cp -n nightly.db usb/nightly.db; echo "exit $?"
exit 1
$ hdiutil detach -quiet usb
$ kill $app; wait $app
```

So make the backup on the local disk first, then copy the finished file. `cp -n` does not
overwrite a file that is already there.

## Restoring

Stop the app first. Then move the old database **and its side files** out of the way before
you copy the backup in: `app.db-wal`, `app.db-shm` and `app.db-journal`, whichever exist.
SQLite's [corruption guide](https://sqlite.org/howtocorrupt.html) lists overwriting a database
file without dealing with its hot journal among the actions likely to corrupt it.

`restore.sh` moves them into a new folder each time, and does not copy if a move fails. If your
database has another name, change only the `db=app.db` line:

```sh
#!/bin/sh
# Usage: sh restore.sh BACKUP.db
# Run it in the folder that holds app.db, with the app stopped.
set -e
db=app.db
[ -f "$1" ] || { echo "no such backup: $1" >&2; exit 1; }
old=$(mktemp -d old.XXXXXX)
for f in "$db" "$db-wal" "$db-shm" "$db-journal"; do
  if [ -e "$f" ]; then mv "$f" "$old"/; fi
done
cp -n "$1" "$db"
echo "restored $1"
```

In the folder from the last section the app has been stopped with `kill`, so its WAL is
still there, and there is no journal:

```console
$ sh ../restore.sh nightly.db; echo "exit $?"
restored nightly.db
exit 0
$ ls old.*
app.db
app.db-shm
app.db-wal
$ sqlite3 app.db 'SELECT count(*) FROM orders'
500
$ sqlite3 app.db 'PRAGMA journal_mode'
delete
```

`sqlite-backup.py` saves its backup in `delete` journal mode. `app.py` turns WAL on itself; if your
app does not, run `PRAGMA journal_mode=WAL` once after restoring.

### A leftover `-journal` file damaged the restored copy

A database in the default rollback journal mode (`delete`) uses `app.db-journal`, and an app
that dies during a write can leave it behind. `crash.py` updates every row and waits without committing:

```python
import sqlite3, time

db = sqlite3.connect("app.db", isolation_level=None)
db.execute("PRAGMA cache_size=1")   # these two lines make SQLite write
db.execute("PRAGMA cache_spill=1")  # into app.db before the commit
db.execute("BEGIN")
db.execute("UPDATE orders SET item = item || ' changed'")
print("updated, not committed", flush=True)
time.sleep(600)
```

Make a database with 10000 rows, back it up, grow it to 30000 rows, and kill the app in the
middle of the update. Then keep a copy of the crashed folder in `wrong-way`:

```console
$ mkdir ../five && cd ../five
$ sqlite3 app.db "CREATE TABLE orders(id INTEGER PRIMARY KEY, item TEXT); WITH RECURSIVE n(i) AS (SELECT 1 UNION ALL SELECT i+1 FROM n WHERE i<10000) INSERT INTO orders(item) SELECT 'item-'||i FROM n"
$ sqlite3 app.db ".backup nightly.db"
$ sqlite3 app.db "INSERT INTO orders(item) SELECT item FROM orders; INSERT INTO orders(item) SELECT item FROM orders LIMIT 10000"
$ python3 ../crash.py > app.log & app=$!
$ while kill -0 $app 2>/dev/null && ! grep -q committed app.log; do sleep 1; done; cat app.log
updated, not committed
$ kill -9 $app; wait $app
$ ls app.db*
app.db
app.db-journal
$ cp -R . ../wrong-way
```

First the incomplete way, in `wrong-way`: move `app.db` aside, leave the journal, copy the backup in.

```console
$ cd ../wrong-way
$ mkdir old && mv app.db old/ && cp -n nightly.db app.db; echo "exit $?"
exit 0
$ sqlite3 app.db 'SELECT count(*) FROM orders'
Error: stepping, database disk image is malformed (11)
$ ls app.db*
app.db
$ sqlite3 old/app.db 'SELECT count(*) FROM orders'
20688
$ sqlite3 old/app.db 'PRAGMA quick_check(1)'
*** in database main ***
Tree 2 page 2 cell 104: Rowid 24814 out of order
```

The journal is gone, and the database you moved aside is damaged too: it had 30000 rows before
the crash, and now it counts 20688 and fails the check.

Now the same crash, restored with the script, in `five`:

```console
$ cd ../five
$ sh ../restore.sh nightly.db; echo "exit $?"
restored nightly.db
exit 0
$ sqlite3 app.db 'SELECT count(*) FROM orders'
10000
$ sqlite3 app.db 'PRAGMA integrity_check'
ok
$ ls old.*
app.db
app.db-journal
$ sqlite3 old.*/app.db 'SELECT count(*) FROM orders; PRAGMA integrity_check'
30000
ok
```

Here the old database is intact: opening it used the journal beside it to undo the unfinished
update.

Running it again makes a second folder instead of writing over the first. And when a file
cannot be moved (here I lock `app.db` with `chflags uchg`), it stops before the copy:

```console
$ sh ../restore.sh nightly.db; echo "exit $?"
restored nightly.db
exit 0
$ ls -d old.* | wc -l
       2
$ chflags uchg app.db
$ sh ../restore.sh nightly.db; echo "exit $?"
mv: rename app.db to old.XXXXXX/app.db: Operation not permitted
exit 1
$ chflags nouchg app.db
```

(The real folder name has six random characters where this shows `XXXXXX`.) If it stops like
that, some files may already have been moved, so keep the app stopped until a run succeeds.
The old files can then be split between two `old.*` folders; put a database and its side
files back together before you open the old copy.

## Checklist

- [ ] `sqlite3 app.db 'PRAGMA journal_mode'`: does it say `wal`?
- [ ] Search your scripts for `cp`, `rsync` or `scp` of a `.db` / `.sqlite` file.
- [ ] Back up with `.backup` (to a new file name: it overwrites), `VACUUM INTO` or
      `Connection.backup()`.
- [ ] Make sure the source exists before `sqlite3` opens it.
- [ ] Open the backup and count rows in a table you know. `integrity_check` alone is not enough.
- [ ] Test the backup while the app is running, not only while it is stopped.
- [ ] When restoring, stop the app and move the old database and any `-wal`, `-shm` and
      `-journal` files into a new folder before copying the backup in.

Tested on macOS 26.5.2 (Apple silicon) with the system `sqlite3` 3.51.0, `/usr/bin/python3`
3.8.2. The console blocks were replayed from start to end in zsh 5.9 and `/bin/bash` 3.2.57; apart
from job-control messages the output was the same. Linux and other SQLite builds were not tested.
