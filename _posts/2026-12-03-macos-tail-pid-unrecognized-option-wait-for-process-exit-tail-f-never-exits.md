---
title: "macOS `tail: unrecognized option --pid`: the restart script doesn't wait, and `tail -f log --pid` never exits"
description: >-
  macOS tail (BSD) has no `--pid`. The Linux idiom for "wait until this
  process is gone", `kill "$old"; tail --pid="$old" -f /dev/null`, prints
  "tail: unrecognized option `--pid=…'" and exits 1 at once, so a restart
  script starts the new server while the old one is still shutting down:
  "OSError: [Errno 48] Address already in use", the script says "started"
  and exits 0, and a few seconds later no server is running. Written after
  the file name, `tail -f job.log --pid="$job"` takes `--pid=…` as a file
  name ("No such file or directory") and keeps following the log after
  the job is gone. `wait`
  only works for your own children (exit 127), `kill -0` fails for other
  users' processes. Fixes: a `ps -p` loop with a time limit (or
  `caffeinate -w`), and an offset-based follow loop — killing a background
  `tail -f` when the job ends lost the last third of the output in 20 of
  20 runs.
tags: [macos, tail, shell, process, bsd]
---

A restart script that works on Linux, run on a Mac:

```console
$ ./restart-linux.sh; echo "exit $?"
tail: unrecognized option `--pid=79987'
usage: tail [-F | -f | -r] [-q] [-b # | -c # | -n #] [file ...]
started: 79997
exit 0
```

It printed "started" and exited 0. Three seconds later the server log
says otherwise:

```text
stopping: finishing in-flight work...
Traceback (most recent call last):
  File "server.py", line 4, in <module>
    s.bind(("127.0.0.1", 47391))
OSError: [Errno 48] Address already in use
stopped
```

The new server started while the old one was still finishing its work,
could not bind the port, and died. Then the old one stopped as asked. Now
nothing is running, and the PID file points at a dead process.

The line meant to prevent this, `tail --pid="$old" -f /dev/null`, is a
GNU coreutils option. macOS `tail` doesn't have it. Below: the reproduction,
the second form of the same idiom that hangs instead of failing, and fixes
that work with the `/bin/sh`, `ps` and `tail` that come with macOS.

## Reproduce: the restart script that doesn't wait

In a scratch folder:

```console
$ T=$(mktemp -d)
$ cd "$T"
```

A small server that takes two seconds to shut down (like a real one
finishing requests or flushing data). It listens on `127.0.0.1:47391`; pick
another port if that one is taken on your Mac. Save this as `server.py`:

```python
import signal, socket, sys, time

s = socket.socket()
s.bind(("127.0.0.1", 47391))
s.listen()

def stop(*_):
    print("stopping: finishing in-flight work...", flush=True)
    time.sleep(2)
    print("stopped", flush=True)
    sys.exit(0)

signal.signal(signal.SIGTERM, stop)
print("listening on 127.0.0.1:47391", flush=True)
while True:
    time.sleep(1)
```

Save this as `start.sh`:

```sh
#!/bin/sh
/usr/bin/python3 server.py >> server.log 2>&1 &
echo $! > server.pid
echo "started: $!"
```

And the restart script, the way it is often written for Linux. The old
server is not a child of this script (an earlier `start.sh` started it), so
`wait` can't be used; `tail --pid=PID -f /dev/null` is the GNU trick for
"block until PID exits". Save this as `restart-linux.sh`:

```sh
#!/bin/sh
old=$(cat server.pid)
kill "$old"
tail --pid="$old" -f /dev/null    # wait until the old server has exited
./start.sh
```

Start the server, then restart it:

```console
$ chmod +x start.sh restart-linux.sh
$ ./start.sh
started: 79987
$ sleep 1; cat server.log
listening on 127.0.0.1:47391
$ ./restart-linux.sh; echo "exit $?"
tail: unrecognized option `--pid=79987'
usage: tail [-F | -f | -r] [-q] [-b # | -c # | -n #] [file ...]
started: 79997
exit 0
$ sleep 3; cat server.log
listening on 127.0.0.1:47391
stopping: finishing in-flight work...
Traceback (most recent call last):
  File "server.py", line 4, in <module>
    s.bind(("127.0.0.1", 47391))
OSError: [Errno 48] Address already in use
stopped
$ ps -p "$(cat server.pid)"; echo "exit $?"
  PID TTY           TIME CMD
exit 1
```

(Your PIDs will differ.) What happened:

1. `kill` sent SIGTERM; the old server began its two-second shutdown.
2. `tail --pid=…` printed the usage to stderr and exited 1 immediately.
   Nothing checks that status, so the script went on.
3. `start.sh` launched the new server in the background and printed
   "started". The script's exit status is the last command's: 0.
4. The new server tried to bind a port the old one still held and exited
   with `Address already in use`. Two seconds later the old one exited too.

The usage line is the whole story: `-F`, `-f`, `-r`, `-q`, `-b`, `-c`,
`-n`. No long options at all:

```console
$ tail --pid=1 -f /dev/null; echo "exit $?"
tail: unrecognized option `--pid=1'
usage: tail [-F | -f | -r] [-q] [-b # | -c # | -n #] [file ...]
exit 1
```

If a launchd agent or a cron-style job runs this script, the "exit 0" is
all it records.

## The other form: `tail -f log --pid=…` follows forever

The second common use of `--pid` is "show the log of a background job
while it runs, then stop". Often the option is written after the file
name. Save this as `job.sh`:

```sh
#!/bin/sh
for i in 1 2 3; do echo "step $i"; sleep 0.3; done
echo "build finished"
exit 3
```

Save this as `follow-linux.sh`:

```sh
#!/bin/sh
: > job.log                           # create the log before anyone reads it
./job.sh > job.log 2>&1 &
job=$!
tail -n +1 -f job.log --pid="$job"    # show the log until the job ends
wait "$job"; echo "job exit $?"
```

```console
$ chmod +x job.sh follow-linux.sh
$ ./follow-linux.sh
tail: --pid=80998: No such file or directory

==> job.log <==

==> job.log <==
step 1
step 2
step 3
build finished
```

There is no "unrecognized option" this time. macOS `tail` stops reading
options at the first file name, so `--pid=80998` was taken as a second
*file* name. That file doesn't exist; tail reports it and goes on following
`job.log` (with `==> job.log <==` headers, as it does for more than one
file). The job finished in about a second, but the script doesn't return:
three seconds later (twelve in an earlier run) the job is gone and tail is
still following, as `ps` from a second terminal shows:

```console
$ ps -o pid,args -p 80996,80998,80999
  PID ARGS
80996 /bin/sh ./follow-linux.sh
80999 tail -n +1 -f job.log --pid=80998
```

(80996 is the script, 80998 the job, 80999 tail.) A CI step or a
scheduled job written this way runs until something kills it, and the
job's exit status (3 here) is never reported. To stop it, kill the tail
by its PID (`kill 80999`): the script then prints
`./follow-linux.sh: line 5: 80999 Terminated: 15 ...` and `job exit 3`.

## What doesn't work as a replacement

**`wait`** only waits for children of the current shell. The old server
was started by a different `start.sh` process, so it gets the same answer
as any other process that isn't a child, for example PID 1:

```console
$ sh -c 'wait 1'; echo "exit $?"
sh: wait: pid 1 is not a child of this shell
exit 127
```

(bash and zsh print the same message and also exit 127.)

**`while kill -0 "$pid"`** loops are common (an [earlier post](/2026/10/pgrep-f-wait-loop-never-ends-wait-on-pid/)
used one for the user's own job, where it works), but `kill -0` fails when the
process exists and belongs to another user (here PID 1, launchd, owned by
root). The loop then thinks the process is gone:

```console
$ sh -c 'kill -0 1'; echo "exit $?"
sh: line 0: kill: (1) - Operation not permitted
exit 1
$ ps -p 1 > /dev/null; echo "exit $?"
exit 0
```

`ps -p PID` exits 0 while the process exists, whoever owns it, and 1 once
it is gone.

## Fix 1: wait for the PID with `ps -p` and a time limit

Save this as `wait_gone.sh`:

```sh
# wait_gone PID [SECONDS]: return 0 once PID has exited,
# 1 if it is still running after SECONDS (default 10).
wait_gone() {
  end=$(( $(date +%s) + ${2:-10} ))
  while ps -p "$1" > /dev/null; do
    if [ "$(date +%s)" -ge "$end" ]; then
      echo "pid $1 still running after ${2:-10} s" >&2
      return 1
    fi
    sleep 0.1
  done
}
```

It checks the clock rather than counting `sleep 0.1` rounds: a first
version that counted 20 rounds for "2 s" took 4.7 s in one run here. With
whole seconds from `date +%s` the limit lands within a second of what you
ask for (1.9 to 2.1 s for `2` in three runs). The restart script uses it, and also checks
that the new server is still alive a second after starting, so a failed
start is no longer reported as success. Save this as `restart.sh`:

```sh
#!/bin/sh
. ./wait_gone.sh
old=$(cat server.pid)
kill "$old"
wait_gone "$old" 10 || exit 1
./start.sh
sleep 1
if ! ps -p "$(cat server.pid)" > /dev/null; then
  echo "new server exited, see server.log" >&2
  exit 1
fi
```

The broken restart left no server running, so start one first:

```console
$ chmod +x restart.sh
$ : > server.log
$ ./start.sh
started: 80031
$ sleep 1
$ ./restart.sh; echo "exit $?"
started: 80059
exit 0
$ cat server.log
listening on 127.0.0.1:47391
stopping: finishing in-flight work...
stopped
listening on 127.0.0.1:47391
```

"stopped" now comes before the new "listening". The time limit, tried on
a process that will not exit while we wait (launchd):

```console
$ sh -c '. ./wait_gone.sh; wait_gone 1 2'; echo "exit $?"
pid 1 still running after 2 s
exit 1
```

I also checked the other branch off-post: with a different process holding
port 47391, `restart.sh` printed "new server exited, see server.log" and
exited 1.

A ready-made alternative on macOS is `caffeinate -w PID`, which returns
when that process exits — any process, not only children. Stopping the
server this way (it takes about two seconds to shut down):

```console
$ kill "$(cat server.pid)"; time caffeinate -w "$(cat server.pid)"; echo "exit $?"
caffeinate -w "$(cat server.pid)"  0.01s user 0.01s system 0% cpu 2.146 total
exit 0
$ tail -n 2 server.log
stopping: finishing in-flight work...
stopped
```

It has no time limit, and while it waits it holds a power assertion
(per `man caffeinate`, the assertion is released once the
process exits), so the Mac won't idle-sleep during the wait. For a restart
script the `ps -p` loop with a limit is the safer default.

A PID number can be reused by a new process after the old one exits. Both
`ps -p` and `caffeinate -w` only see a number, so keep the wait short and
right after the `kill`, as here.

## Fix 2: follow a log until the process exits

The obvious rewrite of `tail -f --pid` is: start `tail -f` in the
background, wait for the job, kill the tail. It runs and exits — but it
loses output. A job that writes a lot just before it ends shows the
problem. Save this as `burst.sh`:

```sh
#!/bin/sh
echo "compiling"
sleep 0.5
seq 1 20000          # a lot of output right at the end
echo "build finished"
```

Save this as `follow-kill.sh`:

```sh
#!/bin/sh
: > job.log
./burst.sh > job.log 2>&1 &
job=$!
tail -n +1 -f job.log &
t=$!
wait "$job"; rc=$?
kill "$t"                             # stop following once the job is done
echo "job exit $rc"
```

```console
$ chmod +x burst.sh follow-kill.sh
$ ./follow-kill.sh | tail -n 3
12772
12773
1277job exit 0
$ wc -l < job.log
   20002
```

The log has 20,002 lines; the output stopped at line 12,773 and a cut
"1277", with "job exit 0" glued to it. `wait` returned as soon as the job exited, and `kill`
stopped tail before it had read the rest of the file. The exact number
changes from run to run; in 20 runs here the last line, "build finished",
was missing every time.

Instead, read the file by byte offset, and make one last read *after*
seeing that the process is gone. Save this as `follow.sh`:

```sh
#!/bin/sh
# follow_until_exit PID FILE: print FILE as it grows; after PID exits,
# print what is left and return.
follow_until_exit() {
  off=0
  while :; do
    alive=no
    ps -p "$1" > /dev/null && alive=yes      # check first, then read
    size=$(( $(wc -c < "$2") ))
    if [ "$size" -gt "$off" ]; then
      tail -c +"$((off + 1))" "$2" | head -c "$((size - off))"
      off=$size
    fi
    [ "$alive" = yes ] || return 0
    sleep 0.5
  done
}

: > job.log
./burst.sh > job.log 2>&1 &
job=$!
follow_until_exit "$job" job.log
wait "$job"; echo "job exit $?"
```

The order matters: the liveness check comes before the size check, so
anything written before the process died is included in the final read.
`$(( ... ))` strips the spaces macOS `wc -c` puts in front of the number.
`head -c` stops at the size measured, so bytes written after the
measurement are printed on the next round, not twice.

```console
$ chmod +x follow.sh
$ ./follow.sh | tail -n 3
20000
build finished
job exit 0
$ ./follow.sh | wc -l
   20003
```

All 20,002 log lines plus the "job exit" line, in 20 runs out of 20. The
job's exit status comes through too (`job.sh` with `exit 3` gives
`job exit 3`). It also works for a process you didn't start: I ran
`burst.sh` from another shell (parent PID 1) and called
`follow_until_exit` with its PID — all 20,002 lines. Only the final
`wait` is for your own child; for anyone else's process it says "not a
child of this shell" and there is no exit status to get.

Limits of this loop: it expects the file to only grow. If the log is
truncated or rotated while you follow it, start over with a fresh offset.

## Clean up

The server was already stopped by PID above. (Stop test processes by
their PID, not by a name pattern — a pattern like "server.py" also matches
every other `server.py` running on the machine.) Check that nothing is left on the port, then
remove the folder:

```console
$ lsof -nP -iTCP:47391; echo "exit $?"
exit 1
$ cd /
$ rm -r "${T:?}"
```

## Checklist

- macOS `/usr/bin/tail` has no `--pid` and no long options. Its usage line
  is `tail [-F | -f | -r] [-q] [-b # | -c # | -n #] [file ...]`.
- `tail --pid=PID -f /dev/null` prints "unrecognized option" and exits 1
  immediately — a script that doesn't check it carries on, and a restart
  races the old process ("Address already in use").
- `tail -f FILE --pid=PID` (option after the file name) treats `--pid=PID`
  as a missing file and keeps following FILE after the process is gone.
- `wait PID` works only for children of the same shell (otherwise "is not
  a child of this shell", exit 127). `kill -0 PID` fails with "Operation
  not permitted" for another user's process. `ps -p PID > /dev/null` tells
  "exists" from "gone".
- Wait with a `ps -p` loop and a time limit, or `caffeinate -w PID` (no
  limit, holds a sleep assertion while waiting).
- Don't follow a log with background `tail -f` + `kill` when the end of
  the log matters: the kill can come before tail has read it. Read by
  offset and do one last read after the process is gone.
- After restarting something, check that the new process is still alive
  before printing "started".

Related: [macOS `flock: command not found`](/2026/11/macos-flock-command-not-found-script-never-runs-exit-0-lockf/)
and [a `pgrep -f` wait loop that never ends](/2026/10/pgrep-f-wait-loop-never-ends-wait-on-pid/).

*Tested on 2026-12-03 on macOS 26.5.2 (Apple silicon) with `/usr/bin/tail`
(text_cmds-199), `/bin/sh` (bash 3.2.57), zsh 5.9, `/usr/bin/python3`
3.8.2, `/usr/bin/caffeinate`. Not tested: GNU coreutils tail (its `--pid`
is described from the coreutils documentation, not run here), Linux, older
macOS versions.*
