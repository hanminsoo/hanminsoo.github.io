---
title: "macOS `base64: invalid argument file` — `$(base64 -w0 image)` is empty, exit 64, and the script still says it's done"
description: >-
  macOS base64 (FreeBSD bintrans) takes no file operand: `base64 photo.jpg`
  and the Linux idiom `base64 -w0 photo.jpg` print "base64: invalid
  argument photo.jpg" plus usage and exit 64. `-w0` is not the problem — it
  is accepted. In a script, `b64=$(base64 -w0 "$img")` is empty, the JSON
  goes out as `"data":""` and the script exits 0. On the decode side,
  `base64 -d in.b64 > out.jpg` leaves a 0-byte out.jpg. `-i` is the input
  file, not GNU's --ignore-garbage, so `… | base64 -di` fails with "option
  requires an argument -- i" (the man page says otherwise). Fix: read the
  file on stdin (`base64 < "$img"`) with pipefail and an empty check, or
  `base64 -i in -o out` on macOS only.
tags: [macos, base64, shell, bash, bsd]
---

A script that packs an image into JSON for an API, run on a Mac:

```console
$ ./make-payload.sh photo.jpg; echo "exit $?"
base64: invalid argument photo.jpg
Usage:	base64 [-Ddh] [-b num] [-i in_file] [-o out_file]
  -b, --break       break encoded output up into lines of length num
  -D, -d, --decode  decode input
  -h, --help        display this message
  -i, --input       input file (default: "-" for stdin)
  -o, --output      output file (default: "-" for stdout)
payload.json: 31 bytes
exit 0
$ cat payload.json
{"name":"photo.jpg","data":""}
```

Exit 0, and a payload with an empty image. If the script runs from cron or
launchd and its stderr goes to a log nobody reads, the only line you see is
`payload.json: 31 bytes`.

The obvious suspect is `-w0`. It isn't: macOS `base64` accepts `-w`. What it
does not accept is the **file name**.

## Reproduce

In a scratch folder, with 3000 random bytes standing in for a photo:

```console
$ T=$(mktemp -d)
$ cd "$T"
$ head -c 3000 /dev/urandom > photo.jpg
```

Save this as `make-payload.sh` — the usual Linux way to get one line of
base64 (`-w0` turns off GNU's line wrapping):

```bash
#!/bin/bash
img=${1:?usage: make-payload.sh IMAGE}
b64=$(base64 -w0 "$img")
printf '{"name":"%s","data":"%s"}\n' "$(basename "$img")" "$b64" > payload.json
echo "payload.json: $(wc -c < payload.json | tr -d ' ') bytes"
```

```console
$ chmod +x make-payload.sh
$ ./make-payload.sh photo.jpg; echo "exit $?"
base64: invalid argument photo.jpg
Usage:	base64 [-Ddh] [-b num] [-i in_file] [-o out_file]
  -b, --break       break encoded output up into lines of length num
  -D, -d, --decode  decode input
  -h, --help        display this message
  -i, --input       input file (default: "-" for stdin)
  -o, --output      output file (default: "-" for stdout)
payload.json: 31 bytes
exit 0
```

`base64` exits 64, but that status only reaches the assignment
`b64=$(…)`. The script goes on, and its own exit status is that of the last
`echo`. With `bash -e` it stops at the assignment:

```console
$ bash -e ./make-payload.sh photo.jpg 2>/dev/null; echo "exit $?"
exit 64
```

## Why: no file operand, `-i` is the input file

Take the options away and it still fails; give the same `-w0` a file on
stdin and it works:

```console
$ base64 photo.jpg 2>&1 | head -1
base64: invalid argument photo.jpg
$ base64 photo.jpg 2>/dev/null; echo "exit $?"
exit 64
$ base64 -w0 < photo.jpg | wc -c
    4001
$ base64 -w 76 < photo.jpg | awk '{print length}' | sort -n | uniq -c
   1 48
  52 76
```

(4000 characters plus a newline; with `-w 76`, 52 lines of 76 and one of 48.)

The usage line shows how this `base64` wants its file: `-i in_file`, or on
stdin. Any leftover word is an "invalid argument", even `-` and a name
after `--`:

```console
$ base64 - < photo.jpg 2>&1 | head -1
base64: invalid argument -
$ base64 -- photo.jpg 2>&1 | head -1
base64: invalid argument photo.jpg
$ base64 -i photo.jpg | wc -c
    4001
$ base64 --version
FreeBSD base64
```

The man page (`man base64` opens BINTRANS(1)) lists `-i input_file` and
`--input=input_file` and no file operand in the `base64` synopsis — though
its description still says "base64 reads standard input or file if it is
provided". Its own option list a few screens down agrees with the
usage line, not with that sentence:

```console
$ man base64 | col -b | grep -A1 '^     -i input_file'
     -i input_file, --input=input_file
	    Read input from input_file.  The default is stdin; passing "-"
```

That `-i` clashes with GNU, where `-i` is `--ignore-garbage` (GNU docs; I
didn't run GNU base64). The man page here claims both are accepted:

```console
$ man base64 | col -b | grep -A2 'Options --wrap'
     standard output.  Options --wrap (or -w) and --ignore-garbage (or -i) are
     accepted for compatibility with GNU base64, but the latter is
     unimplemented and silently ignored.
```

The same page, a few lines up — and it contradicts the `-i input_file`
entry above. On this Mac `-i` and `--ignore-garbage` don't work that way:

```console
$ printf 'aGVsbG8K\n' | base64 -di 2>&1 | head -1
base64: option requires an argument -- i
$ printf 'aGVsbG8K\n' | base64 -d --ignore-garbage 2>&1 | head -1
base64: unrecognized option `--ignore-garbage'
$ printf 'aGVsbG8K\n' | base64 -di 2>/dev/null; echo "exit $?"
exit 64
```

## Decoding: a 0-byte output file

The same thing on the way back. The shell creates `back.jpg` before
`base64` runs, so a failed decode leaves an empty file behind:

```console
$ base64 < photo.jpg > photo.b64
$ base64 -d photo.b64 > back.jpg 2>/dev/null; echo "exit $?"
exit 64
$ ls -l back.jpg | awk '{print $5, $NF}'
0 back.jpg
```

A later step that only checks "does back.jpg exist" will pass.

(`-di` with a file after it does work here, but only because the file
becomes `-i`'s value — it is "decode, input file photo.b64", not GNU's
"decode, ignore garbage":)

```console
$ base64 -di photo.b64 > back0.jpg; echo "exit $?"
exit 0
$ cmp back0.jpg photo.jpg && echo same
same
```

## Fix: read the file on stdin, and check the result

Decoding first:

```console
$ base64 -d < photo.b64 > back.jpg; echo "exit $?"
exit 0
$ cmp back.jpg photo.jpg && echo same
same
$ base64 -d -i photo.b64 -o back2.jpg; echo "exit $?"
exit 0
$ cmp back2.jpg photo.jpg && echo same
same
```

`-i` / `-o` is the macOS spelling (on GNU `-i` is `--ignore-garbage` per the GNU docs; not tested here). With a
missing input, neither form leaves an empty output file:

```console
$ base64 -d -i missing.b64 -o back3.jpg; echo "exit $?"
base64: missing.b64: No such file or directory
exit 1
$ ls back3.jpg
ls: back3.jpg: No such file or directory
$ base64 -d < missing.b64 > back4.jpg; echo "exit $?"
zsh: no such file or directory: missing.b64
exit 1
$ ls back4.jpg
ls: back4.jpg: No such file or directory
```

(The shell opens `<` before `>`, and stops at the first one that fails.)

For the payload script, save this as `make-payload-fixed.sh`:

```bash
#!/bin/bash
set -o pipefail
img=${1:?usage: make-payload-fixed.sh IMAGE}

# macOS base64 takes no file operand: read the file on stdin.
# tr -d '\n' removes line breaks (GNU base64 wraps at 76 by default).
b64=$(base64 < "$img" | tr -d '\n') || { echo "cannot encode $img" >&2; exit 1; }
[ -n "$b64" ] || { echo "nothing encoded: $img" >&2; exit 1; }

printf '{"name":"%s","data":"%s"}\n' "$(basename "$img")" "$b64" > payload.json
echo "payload.json: $(wc -c < payload.json | tr -d ' ') bytes"
```

- `base64 < "$img"` works on macOS. GNU base64 also reads stdin when given
  no file (GNU docs), so it should work there too — I only ran it on macOS.
- macOS base64 does not wrap by default (one line); GNU wraps at 76
  (GNU docs). `tr -d '\n'` gives one line either way, so no `-w0` needed.
- Without `pipefail`, bash gives the `$(…)` the status of `tr`, which is 0
  even when the shell could not open the file (shown below).
- The `[ -n ]` check catches an empty file and anything else that
  produces no output.

```console
$ chmod +x make-payload-fixed.sh
$ ./make-payload-fixed.sh photo.jpg; echo "exit $?"
payload.json: 4031 bytes
exit 0
$ /usr/bin/python3 -c 'import json,base64,sys; sys.stdout.buffer.write(base64.b64decode(json.load(open("payload.json"))["data"]))' > back5.jpg
$ cmp back5.jpg photo.jpg && echo same
same
$ ./make-payload-fixed.sh nofile.jpg; echo "exit $?"
./make-payload-fixed.sh: line 7: nofile.jpg: No such file or directory
cannot encode nofile.jpg
exit 1
$ : > empty.jpg
$ ./make-payload-fixed.sh empty.jpg; echo "exit $?"
nothing encoded: empty.jpg
exit 1
```

The round trip through the JSON gives back the same bytes, and both
failures stop the script with exit 1. Why `pipefail` is there — the same
line in bash, without and with it:

```console
$ bash -c 'b64=$(base64 < nofile.jpg | tr -d "\n"); echo "exit $?"'
bash: nofile.jpg: No such file or directory
exit 0
$ bash -c 'set -o pipefail; b64=$(base64 < nofile.jpg | tr -d "\n"); echo "exit $?"'
bash: nofile.jpg: No such file or directory
exit 1
```

Clean up:

```console
$ cd /
$ rm -r "${T:?}"
```

## Checklist

- macOS `base64` takes no file operand. `base64 FILE`, `base64 -w0 FILE`,
  `base64 -d FILE`, even `base64 -`: "invalid argument", usage, exit 64.
- `-w`/`--wrap` is accepted; it is not the cause.
- In `x=$(base64 -w0 "$f")` the failure only empties `x`; the script exits 0
  unless you check (`|| exit`, or `bash -e` stops it with 64).
- `base64 -d FILE > out` leaves a 0-byte `out`.
- `-i` is the input file here, not `--ignore-garbage`: `… | base64 -di`
  fails with "option requires an argument -- i", and `--ignore-garbage` is
  "unrecognized", whatever the man page says.
- Fix: `base64 < "$f"` (with `set -o pipefail` if you pipe it) and check the
  result is not empty; or `base64 -i in -o out` on macOS only.
- After encoding, decode once and `cmp` against the original.

Related: [macOS `base64 -d` on a JWT payload cuts off the end](/2026/11/macos-base64-d-jwt-payload-cut-off-unfinished-json-term-padding/).

*Tested on 2026-12-04 on macOS 26.5.2 (Apple silicon) with
`/usr/bin/base64` (text_cmds-199 per `what /usr/bin/base64`, `--version`:
"FreeBSD base64"),
`/bin/bash` 3.2.57 for the scripts and `/usr/bin/python3` 3.8.2; console
commands run by an interactive zsh 5.9 (`zsh -f -i`, commands fed on
stdin) started with `env -i`, `PATH=/usr/bin:/bin:/usr/sbin:/sbin` and
`TZ=UTC`. Not tested: GNU coreutils base64 (Linux or Homebrew `gbase64`),
older macOS versions, Intel Macs.*
