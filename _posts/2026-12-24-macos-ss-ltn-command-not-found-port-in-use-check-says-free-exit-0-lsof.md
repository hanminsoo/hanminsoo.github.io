---
title: "macOS `ss: command not found` (`ss -ltn`, `netstat -tulpn`) — a port-in-use check says \"free\" and exits 0, then \"Address already in use\" (use lsof)"
description: >-
  macOS has no `ss`, and `netstat -tulpn` does not list listeners either.
  `if ss -ltn | grep -q ":$port "` is false when `ss` is missing, so the script
  says the port is free, exits 0 under sh, sh -e and bash -e -o pipefail alike,
  and the real server then dies with OSError Errno 48 "Address already in use".
  Ask `lsof -nP -iTCP:PORT -sTCP:LISTEN` (exit 0 busy, 1 free) and treat any
  other output as "cannot tell".
date: 2026-12-24
tags: [macos, ss, netstat, lsof, port, address-already-in-use, shell, bsd]
---

A start script that checks whether a port is taken before it launches a dev
server, run on a Mac while another server is already listening on that port:

```console
$ ./check-linux.sh 47392; echo "exit $?"
./check-linux.sh: line 4: ss: command not found
port 47392 is free, starting
exit 0
```

The port is not free. A second server started right after the check dies with:

```console
$ python3 -m http.server 47392 --bind 127.0.0.1
OSError: [Errno 48] Address already in use
```

The check never looked at the port. `ss` does not exist, so the pipeline
`ss -ltn | grep -q ":$port "` is false, and "false" reads as "nobody is
listening". If the "command not found" line goes to a log nobody opens, the
only thing left is `port 47392 is free`.

## Reproduce

In a scratch folder, save as `check-linux.sh` and `chmod +x` it:

```sh
#!/bin/sh
# usage: check-linux.sh PORT
port=$1
if ss -ltn | grep -q ":$port "; then
  echo "port $port is busy"
  exit 1
fi
echo "port $port is free, starting"
```

Start something on a test port, keeping its PID so that you can stop exactly
that process later (the number is whatever your shell prints):

```console
$ python3 -m http.server 47392 --bind 127.0.0.1 >/dev/null 2>&1 &
$ pid=$!
$ echo $pid
36583
```

When you are done, `kill "$pid"` stops that one process and nothing else.

Then run the script as above: "ss: command not found", "free", exit 0. The
script's `-e` modes do not help, because the failing command is the left side
of a pipe whose last command is `grep`, and a failing `if` condition never
stops a script:

```console
$ sh -e ./check-linux.sh 47392; echo "exit $?"
./check-linux.sh: line 4: ss: command not found
port 47392 is free, starting
exit 0
$ bash -e -o pipefail ./check-linux.sh 47392; echo "exit $?"
./check-linux.sh: line 4: ss: command not found
port 47392 is free, starting
exit 0
```

(`ss` is part of Linux's iproute2. I did not run it on Linux.)

## The other Linux spelling does not work either

`netstat -tulpn` is the older one. On macOS `netstat` exists, but in
`/usr/sbin`, which was not on the `PATH` of the shell I used for this (plain
`command not found: netstat`). The `lsof` calls below use the full path
`/usr/sbin/lsof`; for `netstat` I instead changed the `PATH` to
`/usr/bin:/bin:/usr/sbin:/sbin`:

```console
$ netstat -tulpn 2>&1 | head -2
netstat: n: unknown or uninstrumented protocol: Undefined error: 0
Active LOCAL (UNIX) domain sockets
```

BSD `netstat` takes `-p` as a protocol name (`-p tcp`), so `-tulpn` makes it
read `n` as the protocol. It prints an error and then something else (here the
UNIX socket table), which is not a list of listeners, and a `grep` over it may
or may not match.

The BSD form that lists listeners is `netstat -an -p tcp`; the port is
separated from the address by a dot, not a colon, so `":$port "` never matches:

```console
$ netstat -an -p tcp | grep '\.47392 .*LISTEN'
tcp4       0      0  127.0.0.1.47392        *.*                    LISTEN     
```

It works, but it parses a human table. `lsof` has an exit status for the
question.

## Fix: ask lsof, and separate "free" from "cannot tell"

`lsof` is `/usr/sbin/lsof`. `-iTCP:PORT -sTCP:LISTEN` selects listening
sockets on that port, `-n -P` skip name lookups, and its exit status is 0 when
something matched, 1 when nothing did:

```console
$ /usr/sbin/lsof -nP -iTCP:47392 -sTCP:LISTEN; echo "rc=$?"
COMMAND   PID USER   FD   TYPE            DEVICE SIZE/OFF NODE NAME
Python  36583  me     4u  IPv4 0xff9249af7043c7b      0t0  TCP 127.0.0.1:47392 (LISTEN)
rc=0
$ /usr/sbin/lsof -nP -iTCP:47393 -sTCP:LISTEN; echo "rc=$?"
rc=1
```

(The PID, the USER column and the device address are from my run; the user
name is replaced.) Save as `check-mac.sh` and `chmod +x`:

```sh
#!/bin/sh
# usage: check-mac.sh PORT   exit 0 free, 1 busy, 2 cannot tell
# LSOF can point at another lsof (used below to test failures)
case $1 in ''|*[!0-9]*) echo "usage: $0 PORT" >&2; exit 2 ;; esac
port=$1
out=$(${LSOF:-/usr/sbin/lsof} -nP -iTCP:"$port" -sTCP:LISTEN -Fp 2>&1)
rc=$?
if [ "$rc" -eq 0 ]; then
  pid=$(printf '%s\n' "$out" | sed -n '1s/^p//p')
  echo "port $port is busy (pid $pid)"
  exit 1
fi
if [ "$rc" -eq 1 ] && [ -z "$out" ]; then
  echo "port $port is free"
  exit 0
fi
echo "cannot check: lsof exit $rc: $out" >&2
exit 2
```

`-Fp` makes lsof print just `p<pid>` lines, which is easy to parse (it can
print one per socket, hence the `1s`). Only exit 1 *with empty output* means
free. Any other status, or exit 1 with a message, is not allowed to look like
"free"; it gets its own status 2:

```console
$ ./check-mac.sh 47392; echo "exit $?"
port 47392 is busy (pid 36583)
exit 1
$ ./check-mac.sh 47393; echo "exit $?"
port 47393 is free
exit 0
$ ./check-mac.sh; echo "exit $?"
usage: ./check-mac.sh PORT
exit 2
```

To see the "cannot tell" path I pointed `LSOF` at a stub that just runs
`exit 3`, and at a path that does not exist (the shell's own "not found"
status is 127):

```console
$ printf '#!/bin/sh\nexit 3\n' > fake-lsof.sh; chmod +x fake-lsof.sh
$ LSOF=./fake-lsof.sh ./check-mac.sh 47393; echo "exit $?"
cannot check: lsof exit 3: 
exit 2
$ LSOF=/nonexistent/lsof ./check-mac.sh 47393; echo "exit $?"
cannot check: lsof exit 127: ./check-mac.sh: line 6: /nonexistent/lsof: No such file or directory
exit 2
```

In a start script, only a clean "free" lets the server start:

```console
$ ./check-mac.sh 47392 && echo "would start" || echo "not starting"
port 47392 is busy (pid 36583)
not starting
```

A server bound to `::1` (IPv6) is found as well:

```console
$ python3 -m http.server 47394 --bind ::1 >/dev/null 2>&1 &
$ pid6=$!
$ ./check-mac.sh 47394; echo "exit $?"
port 47394 is busy (pid 36838)
exit 1
$ netstat -an -p tcp | grep '\.47394 .*LISTEN'
tcp6       0      0  ::1.47394              *.*                    LISTEN     
```

And after stopping both test servers by PID, the same check says free:

```console
$ kill "$pid" "$pid6"; sleep 1
$ ./check-mac.sh 47392; echo "exit $?"
port 47392 is free
exit 0
```

If you only need yes or no and can accept a connect attempt, `nc -z
127.0.0.1 PORT` also answers by exit status:

```console
$ nc -z 127.0.0.1 47392; echo "nc=$?"
Connection to 127.0.0.1 port 47392 [tcp/*] succeeded!
nc=0
$ nc -z 127.0.0.1 47393; echo "nc=$?"
nc=1
```

(Those two lines were run while the test server was still up.) It connects to
the server, so a server that logs every connection will log it, and it only
asks the one address you give it; I did not test other addresses.

## Checklist

- `ss` does not exist on macOS (`command not found`; `ss -ltn; echo $?`
  prints 127). A check that
  tests the output of `ss | grep` reads that as "port free"; exit 0 even under
  `sh -e` and `bash -e -o pipefail`.
- `netstat -tulpn` on macOS: `-p` wants a protocol, so `n` is read as one; the
  output is not a listener list. `netstat -an -p tcp` is, with `.PORT`.
- `netstat` and `lsof` are in `/usr/sbin`, which may not be on your `PATH`
  (mine was not); use the full path in scripts.
- `lsof -nP -iTCP:PORT -sTCP:LISTEN`: exit 0 busy, exit 1 and no output free;
  anything else (other status, a message) means "cannot tell", exit 2.
- Stop your own test server with `kill "$pid"`, where `pid=$!` was taken when
  you started it; never by name.

Tested on macOS 26.5.2 (Apple silicon), `/bin/sh` (bash 3.2.57), system
`lsof`, `netstat`, `nc`, `python3 -m http.server`. Not tested: Linux `ss`
(documentation only), Intel Macs, other macOS versions, ports under 1024,
sockets owned by other users (lsof may show fewer of them without sudo).
