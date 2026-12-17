---
title: "macOS sleep infinity: usage: sleep number[unit] — keep-alive script exits at once (and the fix that leaves no stray sleep)"
description: >-
  macOS (BSD) sleep does not accept "infinity". It prints "usage: sleep
  number[unit]" and exits 1. In a script that starts a worker and then waits
  with `sleep infinity`, the script goes on to the next line and finishes right away,
  with exit 0 if that line succeeds. Use a `while :; do sleep 86400 & wait $!; done`
  loop with a trap, and kill the sleep too, or it is left behind.
date: 2026-12-17
tags: [macos, sleep, shell, bsd, signals]
---

A small script that starts a worker in the background and then holds the
terminal (or a launchd job) with `sleep infinity` until it is stopped. On a Mac
it does not hold anything:

```console
$ env -i PATH=/usr/bin:/bin /bin/sh keeper.sh; echo "exit $?"
worker 1659
usage: sleep number[unit] [...]
Unit can be 's' (seconds, the default), m (minutes), h (hours), or d (days).
keeper: sleep returned, exiting
exit 0
```

The error is printed, but the script carries on to the next line, ends, and
reports success. If this were a LaunchAgent with `KeepAlive`, I would expect
launchd to start it again over and over, since it keeps quitting. I did not
test this under launchd, only in a shell.

macOS ships BSD `sleep`. Its usage text only lists a number and the units
`s`, `m`, `h`, `d`. I did not test GNU `sleep` or Linux for this post, so
what `infinity` does there is outside what I checked.

## Reproduce

Save this as `keeper.sh`:

```sh
#!/bin/sh
# start a worker, then wait here until we are told to stop
sleep 30 &
worker=$!
echo "worker $worker"
trap 'kill "$worker" 2>/dev/null' EXIT INT TERM
sleep infinity
echo "keeper: sleep returned, exiting"
```

The "worker" is only a `sleep 30` so that there is something to stop. Run it
as shown above. (The EXIT trap did kill the worker; I checked that PID was gone
afterwards with `ps -p`.) `/bin/bash keeper.sh` (bash 3.2.57) printed the same
lines and also exited 0. On its own, the command fails properly with status 1:

```console
$ env -i PATH=/usr/bin:/bin /bin/sh -c 'sleep infinity; echo "status $?"'
usage: sleep number[unit] [...]
Unit can be 's' (seconds, the default), m (minutes), h (hours), or d (days).
status 1
```

In the script, that status is only seen if you look at it. With `set -e` the
script stops at that line:

```console
$ env -i PATH=/usr/bin:/bin /bin/sh -e -c 'sleep infinity; echo reached'; echo "sh -e exit $?"
usage: sleep number[unit] [...]
Unit can be 's' (seconds, the default), m (minutes), h (hours), or d (days).
sh -e exit 1
```

Without `-e`, it goes on, as in the first output.

Which values are accepted? I ran this loop and looked at whether `sleep $v`
was still running half a second later:

```sh
for v in infinity inf Infinity 99999999999 4294967295 2147483648 2147483647 1e9 1d 0.2; do
  env -i PATH=/usr/bin:/bin /bin/sh -c 'sleep '"$v"' 2>/dev/null & p=$!; sleep 0.5;
    if kill -0 $p 2>/dev/null; then kill $p; wait $p 2>/dev/null; echo "running (stopped by me)";
    else wait $p; echo "exit $?"; fi'
done
```

| value | result |
|---|---|
| `infinity`, `inf`, `Infinity` | exit 1 (usage error) |
| `99999999999` | exit 1 |
| `4294967295` | exit 1 |
| `2147483648` | exit 1 |
| `2147483647` | running |
| `1e9` | running |
| `1d` | running |
| `0.2` | exit 0 |

So the largest plain number I got through is 2147483647 seconds (about 68
years). I would not use a magic number for "forever"; the loop below is clearer.

## Fix

Sleep in a loop, and wait for the sleep with `wait`. A trap in `sh` does not run
while a foreground command is still running; it waits for it. I measured this
with a 5 second sleep and a TERM signal sent after 1 second.

`fg.sh` (foreground sleep):

```sh
#!/bin/sh
trap 'echo "trap ran at $(( $(date +%s) - t0 ))s"; exit 0' TERM
t0=$(date +%s)
sleep 5
echo "fg: sleep ended at $(( $(date +%s) - t0 ))s"
```

`bg.sh` (background sleep, then `wait`):

```sh
#!/bin/sh
trap 'echo "trap ran at $(( $(date +%s) - t0 ))s"; kill $nap; exit 0' TERM
t0=$(date +%s)
sleep 5 &
nap=$!
wait "$nap"
echo "bg: sleep ended at $(( $(date +%s) - t0 ))s"
```

```console
$ for s in fg bg; do echo "== $s"; env -i PATH=/usr/bin:/bin /bin/sh $s.sh & k=$!; sleep 1; kill -TERM $k; wait $k; echo "exit $?"; done
== fg
trap ran at 5s
exit 0
== bg
trap ran at 1s
exit 0
```

With a 5 second sleep the trap waited 5 seconds; with `wait` it ran at once. In
the loop below the sleep is a day, so a foreground version would not stop for
up to a day. (That is `/bin/sh` on this Mac; I did not compare other shells.)

Save this as `keeper2.sh`:

```sh
#!/bin/sh
# start a worker, then wait here until we are told to stop
sleep 30 &
worker=$!
echo "worker $worker"
nap=
trap 'kill "$worker" $nap 2>/dev/null; exit 0' INT TERM
while :; do
  sleep 86400 &
  nap=$!
  wait "$nap"
done
```

The `$nap` in the trap matters. Here is a version whose trap is just
`exit 0` (and no worker), `orphan.sh`:

```sh
#!/bin/sh
trap 'exit 0' INT TERM
while :; do
  sleep 86400 &
  wait $!
done
```

```console
$ env -i PATH=/usr/bin:/bin /bin/sh orphan.sh & k=$!; sleep 1
$ ps -A -o pid,ppid,command | awk -v k=$k '$1==k || $2==k || NR==1'
  PID  PPID COMMAND
 1904  1871 /bin/sh orphan.sh
 1906  1904 sleep 86400
$ kill -TERM $k; sleep 1
$ ps -A -o pid,ppid,command | awk '$3=="sleep" && $4=="86400" || NR==1'
  PID  PPID COMMAND
 1906     1 sleep 86400
```

After the script was stopped, the `sleep 86400` stayed, with parent PID 1. It
would run for a day. (I removed it with `kill 1906`, the PID from that output.)

With `keeper2.sh`, where the trap kills `$worker` and `$nap`:

```console
$ env -i PATH=/usr/bin:/bin /bin/sh keeper2.sh > out2.txt 2>&1 & k=$!; sleep 1
$ ps -A -o pid,ppid,command | awk -v k=$k 'NR==1 || $1==k || $2==k'
  PID  PPID COMMAND
 2007  1930 /bin/sh keeper2.sh
 2009  2007 sleep 30
 2010  2007 sleep 86400
$ kill -TERM $k; sleep 1
$ ps -A -o pid=,ppid=,command= | awk '$3=="sleep" && $4=="86400"' | wc -l
       0
```

No `sleep 86400` was left (the count is of processes whose command is exactly
`sleep 86400`).

I also tried `tail -f /dev/null` as a keep-alive: it stayed running for the half
second I looked. How quickly a trap runs while it is the foreground command, I
did not measure.

Clean up by PID only. Keep the `$!` of what you start and kill exactly that;
on a Mac that runs other scripts with their own `sleep`, anything chosen by
command name would reach those too.

## Checklist

- macOS `sleep` takes a number with an optional `s`/`m`/`h`/`d`; `infinity`
  and numbers above 2147483647 give "usage: sleep number[unit]" and exit 1.
- A script without `set -e` goes on after that error. Look at the real
  behaviour (does it stay up?), not at "exit 0".
- For "wait until stopped": `while :; do sleep 86400 & wait $!; done`, with a
  trap that kills both the worker and the background sleep.

Tested on macOS 26.5.2 (Apple silicon), `/bin/sh` and `/bin/bash` 3.2, BSD
`sleep` from `/usr/bin`, `env -i PATH=/usr/bin:/bin`, 2026-12-17. Not tested:
GNU `sleep` or Linux, launchd, the trap delay with `tail -f /dev/null`, other
shells, other macOS versions.
