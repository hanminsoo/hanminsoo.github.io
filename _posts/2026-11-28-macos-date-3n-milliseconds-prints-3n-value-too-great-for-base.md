---
title: "macOS `date +%s%3N` prints `3N` — millisecond timing fails with \"value too great for base\", `%N` works"
description: >-
  On macOS 26, /bin/date supports `%N` (nanoseconds, "compatible with GNU
  date's %N" says the man page) but not the GNU width form `%3N` or `%6N`:
  `date +%s%3N` prints the seconds followed by a literal `3N`, exit 0. The
  Linux millisecond timer `start=$(date +%s%3N) ... $((end - start))` then
  fails in bash with "value too great for base (error token is
  ...3N)", the script goes on and exits 0; zsh says "bad math expression",
  awk silently computes a wrong number, and a log line gets `20:13:31.3N`.
  Fix: `$(( $(date +%s%N) / 1000000 ))`, or cut `%N` down to 3 digits as a
  string. `%N` alone has leading zeros, which bash reads as octal — use `10#`.
tags: [macos, date, shell, bash, zsh, bsd]
---

A script that times a step in milliseconds, copied from a Linux box, run on
a Mac:

```console
$ ./timed.sh; echo "exit $?"
./timed.sh: line 5: 17958968113N: value too great for base (error token is "17958968113N")
done
exit 0
```

No "took ... ms" line, an error about a number base, and exit 0. The number
in the error token ends in `3N`: macOS `date` printed the `3N` of `%3N`
literally.

## Reproduce

Everything runs in a scratch folder:

```console
$ T=$(mktemp -d)
$ cd "$T"
```

Save this as `timed.sh` — the usual GNU way to measure milliseconds:

```bash
#!/bin/bash
start=$(date +%s%3N)
sleep 0.2
end=$(date +%s%3N)
echo "took $((end - start)) ms"
echo "done"
```

```console
$ chmod +x timed.sh
$ ./timed.sh; echo "exit $?"
./timed.sh: line 5: 17958968113N: value too great for base (error token is "17958968113N")
done
exit 0
```

What `date` printed:

```console
$ date +%s%3N; echo "exit $?"
17958968113N
exit 0
$ date +%3N; date +%6N; date +%-N
3N
6N
N
$ date +%s.%N
1795896811.261918000
```

`%N` itself works. The width forms GNU `date` accepts (`%3N` for
milliseconds, `%6N` for microseconds) and the `-` flag are not understood;
`date` writes them out as text and still exits 0. The man page, near the
end:

```console
$ man date | col -b | grep -A1 "conversion specification for nanoseconds"
     The `%N' conversion specification for nanoseconds is a non-standard
     extension.  It is compatible with GNU date's `%N'.
```

"Compatible" covers `%N`, not `%3N`.

## Where the `3N` breaks, and where it doesn't

The same value fails differently depending on what reads it.

**bash** (the script above): `$((...))` rejects `17958968113N` with "value
too great for base". The rest of that line (the `echo "took ..."`) is
skipped, the script goes on to the next line, and its exit status is the
last command's — 0. Under `/bin/sh` (bash 3.2 in POSIX mode) the same error
ends the script with 1:

```console
$ /bin/sh ./timed.sh; echo "exit $?"
./timed.sh: line 5: 17958968113N: value too great for base (error token is "17958968113N")
exit 1
```

**zsh**:

```console
$ zsh -f -c 'start=$(date +%s%3N); end=$(date +%s%3N); echo "took $((end - start)) ms"'; echo "exit $?"
zsh:1: bad math expression: operator expected at `N'
exit 1
```

**test** (`[ -gt ]`), e.g. a timeout check. In zsh (all console commands in
this post run in zsh), then the same line in bash:

```console
$ s=$(date +%s%3N); [ "$s" -gt 0 ] && echo ok; echo "exit $?"
[: integer expression expected: 17958968113N
exit 2
$ bash -c 's=$(date +%s%3N); [ "$s" -gt 0 ] && echo ok; echo "exit $?"'
bash: line 0: [: 17958968113N: integer expression expected
exit 2
```

**awk** gives no error at all. It reads the leading digits and drops the
`N`, so the `3` becomes the last digit of the number — the result is
seconds × 10 + 3, not milliseconds. The two values below are typed in by
hand (two `date +%s%3N` readings from an earlier run), so the output is
the same every time:

```console
$ echo "17958963703N 17958963693N" | awk '{ print $1 - $2 " ms" }'
10 ms
```

That pair is one second apart: 10 "ms" instead of about 1000.

**A log timestamp** is wrong without any error:

```console
$ date '+%H:%M:%S.%3N'; echo "exit $?"
20:13:31.3N
exit 0
```

## Fix: use `%s%N` and divide

`%s%N` is seconds followed by 9 digits of nanoseconds — one integer of
nanoseconds since 1970. Divide by 1,000,000 for milliseconds:

```console
$ echo $(( $(date +%s%N) / 1000000 ))
1795896811776
```

That fits in bash's 64-bit arithmetic (about 1.8 × 10^18 now; the limit is
about 9.2 × 10^18).

The `%N` digits always came out zero-padded to 9 here, and the last three
were always `000` — on this Mac the clock behind `date` gave microseconds,
not nanoseconds:

```console
$ for i in $(seq 1 3000); do date +%N; done > ns.txt
$ awk '{ print length($0) }' ns.txt | sort | uniq -c
3000 9
$ grep -c '000$' ns.txt
3000
$ grep -c '^0' ns.txt
306
```

The last line counts values that start with `0` — see the octal trap below.

Fine for milliseconds; don't read the last three digits as real.

Save this as `timed-fixed.sh`:

```bash
#!/bin/bash
# Elapsed time in milliseconds.
# macOS date has %N but not %3N: take %s%N (nanoseconds) and divide.
now_ms() {
  local ns
  ns=$(date +%s%N) || return 1
  case $ns in
    ''|*[!0-9]*) echo "date did not print a number: $ns" >&2; return 1 ;;
  esac
  echo $(( ns / 1000000 ))
}

start=$(now_ms) || exit 1
sleep 0.2
end=$(now_ms) || exit 1
echo "took $((end - start)) ms"
```

```console
$ chmod +x timed-fixed.sh
$ ./timed-fixed.sh; echo "exit $?"
took 322 ms
exit 0
```

(`sleep 0.2` plus the time to start `date` and the subshells; it changes
from run to run — 253, 367 and 322 ms in three runs here.)

The `case` check is for a `date` that prints something else — `%N` is a
non-standard extension, and I have not tested older macOS versions. Fake
one with a stub `date` that prints `N` literally, first on `PATH`:

```console
$ mkdir stub
$ printf '#!/bin/sh\necho 1795896358N\n' > stub/date
$ chmod +x stub/date
$ PATH="$PWD/stub:$PATH" ./timed-fixed.sh; echo "exit $?"
date did not print a number: 1795896358N
exit 1
```

The script stops with 1 instead of printing a wrong time or exiting 0.

## Fix for a timestamp with milliseconds: cut the string

For display you don't need arithmetic. Take `%N` and drop its last 6
digits with `${t%??????}` (remove the shortest 6-character suffix):

```console
$ t=$(date '+%H:%M:%S.%N'); echo "${t%??????}"
20:13:37.899
```

It truncates (`.921999` would show as `.921`), it does not round. One
`date` call, so the seconds and the fraction come from the same moment.
Two calls (`date +%S` then `date +%N`) can straddle a second.

## Trap: `%N` alone has leading zeros, and bash reads them as octal

If you take `%N` on its own and divide it, bash treats a value starting
with `0` as an octal number. The values below are fixed so the result is
the same every run; real `%N` output starts with `0` about one time in ten
(the `grep -c '^0'` count above):

```console
$ bash -c 'ns=012345000; echo $(( ns / 1000000 ))'
2
$ bash -c 'ns=081234000; echo $(( ns / 1000000 ))'; echo "exit $?"
bash: 081234000: value too great for base (error token is "081234000")
exit 1
$ bash -c 'ns=081234000; echo $(( 10#$ns / 1000000 ))'
81
$ bash -c 'echo $(( 012345000 ))'
2738688
```

`012345000` should give 12 ms; read as octal it is 2738688, so it gives 2,
with no error. `081234000` is not valid octal, hence the same "value too great for
base" message as the `3N` case. `10#` forces base 10. zsh reads leading
zeros as decimal by default (no `octal_zeroes` option set):

```console
$ zsh -f -c 'ns=012345000; echo $(( ns / 1000000 ))'
12
```

`%s%N` never starts with `0` — it begins with the seconds since 1970
(`1795…` now), not with the fraction — so the fix above doesn't need `10#`.

## In zsh: no `date` process at all

zsh's `zsh/datetime` module has the time as seconds and nanoseconds:

```console
$ zsh -f -c 'zmodload zsh/datetime; print $epochtime; print $(( epochtime[1] * 1000 + epochtime[2] / 1000000 ))'
1795896817 940376000
1795896817940
```

Do the math, don't glue the two as strings: unlike `date +%N`,
`epochtime[2]` is a plain number without zero padding. Count its length 300
times, 10 ms apart (`zselect -t 1` waits one hundredth of a second):

```console
$ zsh -f -c 'zmodload zsh/datetime zsh/zselect; for i in {1..300}; do print ${#epochtime[2]}; zselect -t 1; done | sort | uniq -c'
   5 7
  28 8
 267 9
```

Anything shorter than 9 would make `$epochtime[1]$epochtime[2]` wrong.

bash 3.2 (`/bin/bash` on macOS) has no `EPOCHREALTIME`. The variable came
in bash 5.0 — the bash-5.0 section of the
[bash NEWS file](https://tiswww.case.edu/php/chet/bash/NEWS): "There is an
EPOCHREALTIME variable, which expands to the time in seconds since the Unix
epoch with microsecond granularity." I did not test a newer bash:

```console
$ bash -c 'echo "[$EPOCHREALTIME]"'
[]
```

Clean up:

```console
$ cd /
$ rm -r "${T:?}"
```

## Checklist

- macOS `date` (here: macOS 26) has `%N`, but `%3N`, `%6N` and `%-N` come
  out as the literal text `3N`, `6N`, `N`, with exit 0.
- `date +%s%3N` in `$((...))`: bash "value too great for base", rest of the
  line skipped, script exits 0 (`/bin/sh`: exits 1); zsh "bad math
  expression"; `[ -gt ]` "integer expression expected"; awk no error, wrong
  number.
- Milliseconds: `$(( $(date +%s%N) / 1000000 ))`.
- Timestamp with milliseconds: `t=$(date '+%H:%M:%S.%N'); echo "${t%??????}"`
  (truncates).
- `%N` alone in bash arithmetic: leading `0` means octal — write `10#$ns`.
- Check that what `date` printed is all digits before doing math with it.
- The last three `%N` digits were always `000` here (microsecond clock).

Related: [macOS `date: illegal option -- d`](/2026/10/macos-date-illegal-option-d-bsd-date-j-f-v/).

*Tested on 2026-11-28 on macOS 26.5.2 (Apple silicon) with `/bin/date`,
`/bin/bash` 3.2.57, `/bin/sh` (bash 3.2 in POSIX mode), zsh 5.9 and
`/usr/bin/awk`; console commands run by an interactive zsh 5.9
(`zsh -f -i`, commands fed on stdin) started with `env -i`, `PATH=/usr/bin:/bin:/usr/sbin:/sbin`
and `TZ=UTC`. Not tested: GNU coreutils `date` (Linux or Homebrew), older macOS
versions, Intel Macs.*
