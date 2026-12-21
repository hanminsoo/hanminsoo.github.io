---
title: "macOS `uptime: illegal option -- s` (and `-p`) — a reboot check reports \"20808 days\" up (days since 1970)"
description: >-
  macOS uptime has no -s and no -p, and BSD date has no -d, so `date -d
  "$(uptime -s)" +%s` is empty and "now minus nothing" is the number of days
  since 1970: 20808 days on 2026-12-21. In my script that meant "reboot
  needed" on the runs I tried, in sh, bash and zsh. Read the boot time from
  `sysctl -n kern.boottime` instead and refuse to continue when it is not a
  number.
date: 2026-12-21
tags: [macos, uptime, sysctl, shell, bsd, posix]
---

A script that warns when a machine has been up for more than two weeks, run
on a Mac:

```console
$ ./reboot-check.sh; echo "exit $?"
uptime: illegal option -- s
usage: uptime
date: illegal option -- d
usage: date [-jnRu] [-I[date|hours|minutes|seconds|ns]] [-f input_fmt]
            [ -z output_zone ] [-r filename|seconds] [-v[+|-]val[y|m|w|d|H|M|S]]
            [[[[mm]dd]HH]MM[[cc]yy][.SS] | new_date] [+output_fmt]
up since  (20808 days)
reboot needed
exit 1
```

"Up since" is blank, and the Mac, which had been up for 70 days, is said to
have been up for 20808 days. With stderr thrown away (a launchd job, cron) all
that is left is the wrong answer:

```console
$ ./reboot-check.sh 2>/dev/null; echo "exit $?"
up since  (20808 days)
exit 1
```

This one fails the loud way (exit 1), but for the wrong reason: with this
calculation the number does not depend on the boot time at all, because the
boot time is never read. On this Mac it said "reboot needed" every time I ran
it; by the arithmetic below a Mac that had just rebooted would get the same
number, but I did not reboot to check. A check that fires regardless is one
people learn to ignore.

## Reproduce

In a scratch folder, save this as `reboot-check.sh` and `chmod +x` it:

```sh
#!/bin/sh
# reboot-check.sh — warn when the machine has been up for more than 14 days
boot=$(uptime -s)
boot_s=$(date -d "$boot" +%s)
now=$(date +%s)
days=$(( (now - boot_s) / 86400 ))
echo "up since $boot ($days days)"
if [ "$days" -gt 14 ]; then
  echo "reboot needed" >&2
  exit 1
fi
echo "ok"
```

The script was written for Linux: per the procps documentation, `uptime -s`
prints the boot time as a date and `uptime -p` a "pretty" duration, and GNU
`date -d` reads dates. (I did not run these on Linux; busybox and other
minimal `uptime` builds may not have `-s` either.) macOS has none of the
three, and its `uptime` takes no options at all:

```console
$ uptime -s; echo "exit $?"
uptime: illegal option -- s
usage: uptime
exit 1
$ uptime -p; echo "exit $?"
uptime: illegal option -- p
usage: uptime
exit 1
$ date -d "2026-10-11 13:57:18" +%s; echo "exit $?"
date: illegal option -- d
usage: date [-jnRu] [-I[date|hours|minutes|seconds|ns]] [-f input_fmt]
            [ -z output_zone ] [-r filename|seconds] [-v[+|-]val[y|m|w|d|H|M|S]]
            [[[[mm]dd]HH]MM[[cc]yy][.SS] | new_date] [+output_fmt]
exit 1
```

(The `date -d` failure is the subject of
[its own post](/2026/10/macos-date-illegal-option-d-bsd-date-j-f-v/).)

## Where 20808 comes from

Both failures write to stderr, so `$(...)` captures an empty string twice:
`boot` is empty and `boot_s` is empty. In shell arithmetic an empty variable is 0:

```console
$ now=$(date +%s); boot_s=; echo $(( (now - boot_s) / 86400 ))
20808
$ echo $(( $(date +%s) / 86400 ))
20808
```

A variable that expands to nothing is silently 0. An operand that is
literally missing from the expression is an error, in all three shells:

```console
$ sh -c 'echo $(( ($(date +%s) - ) / 86400 ))'
sh: (1797814835 - ) / 86400 : syntax error: operand expected (error token is ") / 86400 ")
$ bash -c 'echo $(( ($(date +%s) - ) / 86400 ))'
bash: (1797814835 - ) / 86400 : syntax error: operand expected (error token is ") / 86400 ")
$ zsh -c 'echo $(( ($(date +%s) - ) / 86400 ))'
zsh:1: bad math expression: operand expected at `) / 86400 '
```

(`/bin/sh` here is bash 3.2 in POSIX mode, hence the same message.) 20808 is the number of
days since 1 January 1970, the same number as today's epoch divided by 86400. The script
did compute something, it just measured from the wrong starting point.

It is the same in all three shells, with the same two error blocks first and
the same last lines:

```console
$ for s in sh bash zsh; do $s reboot-check.sh 2>&1 | tail -2; done
up since  (20808 days)
reboot needed
up since  (20808 days)
reboot needed
up since  (20808 days)
reboot needed
```

`sh -e` does stop, at the first line, but only because `boot=$(uptime -s)` is a
plain assignment whose status is the command's:

```console
$ sh -e reboot-check.sh; echo "exit $?"
uptime: illegal option -- s
usage: uptime
exit 1
```

Do not count on that. Written as `echo "since $(uptime -s)"`, or as
`export BOOT=$(uptime -s)` (the status of `export` hides the failure), the
same `sh -e` goes on:

```console
$ sh -e -c 'echo "since $(uptime -s)"; echo went-on'; echo "exit $?"
uptime: illegal option -- s
usage: uptime
since 
went-on
exit 0
$ sh -e -c 'export BOOT=$(uptime -s); echo went-on'; echo "exit $?"
uptime: illegal option -- s
usage: uptime
went-on
exit 0
```

## Fix: read `kern.boottime`, check it is a number

macOS keeps the boot time in a kernel variable, as epoch seconds:

```console
$ sysctl -n kern.boottime
{ sec = 1791694638, usec = 520771 } Sun Oct 11 13:57:18 2026
$ date -r 1791694638 '+%Y-%m-%d %H:%M'
2026-10-11 13:57
```

Two details. `sysctl` is in `/usr/sbin`, which is not in every `PATH`. In the
shell I ran these from, `PATH` ended in `/usr/local/bin:/usr/bin:/bin`, and
`sysctl` was `command not found: sysctl` until I added `/usr/sbin`, so the
function adds it. And `date -r SECONDS` is the BSD way to print an epoch; on
Linux `date -r` takes a file, so the script tries it and falls back to
`date -d @SECONDS`.

Save this as `boot-time.sh`:

```sh
# boot_epoch — print the boot time as epoch seconds, return 1 if it can't tell
boot_epoch() {
  if [ -r /proc/uptime ]; then            # Linux
    up=$(cut -d. -f1 /proc/uptime)
    case $up in ''|*[!0-9]*) return 1 ;; esac
    echo $(( $(date +%s) - up ))
  else                                    # macOS / BSD (sysctl lives in /usr/sbin)
    sec=$(PATH=$PATH:/usr/sbin:/sbin sysctl -n kern.boottime 2>/dev/null |
          sed -n 's/.*sec = \([0-9][0-9]*\),.*/\1/p')
    case $sec in ''|*[!0-9]*) return 1 ;; esac
    echo "$sec"
  fi
}
```

and `reboot-check2.sh`:

```sh
#!/bin/sh
# reboot-check2.sh — warn when the machine has been up for more than 14 days
max=${1:-14}
. ./boot-time.sh
boot_s=$(boot_epoch) || { echo "cannot read boot time" >&2; exit 2; }
days=$(( ($(date +%s) - boot_s) / 86400 ))
when=$(date -r "$boot_s" '+%Y-%m-%d %H:%M' 2>/dev/null || date -d "@$boot_s" '+%Y-%m-%d %H:%M')
echo "up since $when ($days days)"
if [ "$days" -gt "$max" ]; then
  echo "reboot needed" >&2
  exit 1
fi
echo "ok"
```

```console
$ chmod +x reboot-check2.sh
$ ./reboot-check2.sh; echo "exit $?"
up since 2026-10-11 13:57 (70 days)
reboot needed
exit 1
$ for s in sh bash zsh; do $s reboot-check2.sh 90; echo "exit $?"; done
up since 2026-10-11 13:57 (70 days)
ok
exit 0
up since 2026-10-11 13:57 (70 days)
ok
exit 0
up since 2026-10-11 13:57 (70 days)
ok
exit 0
```

The first run says "reboot needed" because 70 days really is more than 14; with
a limit of 90 days (the argument) it says "ok". Same days, same date, all three
shells. `boot_s=$(boot_epoch) || { ...; exit 2; }` makes "cannot read" a third
state instead of an accidental "reboot needed" or "ok", and the `case` refuses
an empty or non-numeric value before arithmetic sees it. To see the exit 2
path I made a stand-in `sysctl` in `/tmp/rc/fake` and put that directory first
in `PATH` (the function only appends `/usr/sbin`, so the stand-in wins).
First one that prints `garbage` and then one that exits 1:

```console
$ mkdir -p /tmp/rc/fake
$ printf '#!/bin/sh\necho garbage\n' > /tmp/rc/fake/sysctl; chmod +x /tmp/rc/fake/sysctl
$ PATH=/tmp/rc/fake:$PATH ./reboot-check2.sh; echo "exit $?"
cannot read boot time
exit 2
$ PATH=/tmp/rc/fake:$PATH sh reboot-check2.sh; echo "exit $?"
cannot read boot time
exit 2
$ printf '#!/bin/sh\nexit 1\n' > /tmp/rc/fake/sysctl
$ PATH=/tmp/rc/fake:$PATH ./reboot-check2.sh; echo "exit $?"
cannot read boot time
exit 2
$ rm -r /tmp/rc/fake
```

These are stand-ins I wrote, not what a real `sysctl` prints; they only show
that the script stops with 2 instead of doing arithmetic on nothing. I did
not find a way to make the real `sysctl -n kern.boottime` fail on this
machine. The Linux branch (`/proc/uptime`) is written from the file format
and was not run; there is no `/proc/uptime` here.

## If you only want to look at it

```console
$ uptime
10:00  up 70 days, 20:03, 1 user, load averages: 4.01 3.92 3.94
$ who -b
                 system boot  Oct 11 13:57
```

`uptime` is free text for people (the wording is not a format I would parse
without testing other durations; I only saw the one above), and `who -b` has no
year. `sysctl -n kern.boottime` is the one with a number in it.

## Checklist

- `uptime -s`, `uptime -p`: procps (Linux) options, not in macOS `uptime`, which
  accepts no option here: usage message, exit 1.
- `date -d "$(uptime -s)" +%s` fails twice; both outputs are empty, and empty is
  0 in `$(( ))`, so the arithmetic yields days since 1970 (20808 on 2026-12-21),
  not an error.
- Here the wrong number made the check fire on every run I made. Look at what
  your own comparison does with it; I only tested this one.
- macOS: `sysctl -n kern.boottime`, `sed` out `sec = N`, `date -r N` to print it.
  `/usr/sbin` may not be on `PATH`.
- Check the number with `case $x in ''|*[!0-9]*)` before using it.

Tested on macOS 26.5.2 (Apple silicon), `/bin/sh`, bash 3.2.57 and zsh 5.9, system
`uptime`, `date`, `sysctl` (no Homebrew coreutils). Not tested: Linux (the
`/proc/uptime` and `date -d @` branches are untested), Intel Macs, behaviour
across sleep (I did not check whether `kern.boottime` is affected, and the
post does not depend on it).
