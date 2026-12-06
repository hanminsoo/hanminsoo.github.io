---
title: "macOS `seq -s,` leaves a trailing comma — `[1,2,3,4,]`, jq \"Expected another array element\", and the script still exits 0"
description: >-
  On a Mac, `seq -s, 1 4` prints "1,2,3,4," — the separator comes after
  the last number too, and there is no newline at the end. A script that
  builds JSON with `[$(seq -s, 1 "$n")]` writes `{"shards":[1,2,3,4,]}`
  and exits 0; jq then fails with "parse error: Expected another array
  element" (exit 5). The same string breaks SQL `IN (…)` ("near \")\":
  syntax error"), makes `cut -f` say "values may not include zero", and
  gives jq `split(",")` a silent empty last element. `-t` does not remove
  it. Also: `seq 1 0` counts down (prints 1 and 0), and past 999999 seq
  prints 1e+06. Fix: `seq -f %.0f 1 "$n" | paste -sd, -`, check N, and
  validate the JSON before you replace the old file.
tags: [macos, seq, shell, json, bsd]
---

A script that writes the list of shards for a job, run on a Mac:

```console
$ ./shards.sh 4; echo "exit $?"
wrote shards.json (4 shards)
exit 0
$ cat shards.json
{"shards":[1,2,3,4,]}
$ jq .shards shards.json; echo "exit $?"
jq: parse error: Expected another array element at line 1, column 20
exit 5
```

The script reports success. The file has a comma after the last number,
and whatever reads it next fails — in a different script, maybe hours
later. The comma comes from `seq -s,`.

## Reproduce

In a scratch folder (`T=$(mktemp -d); cd "$T"`), save this as
`shards.sh` and `chmod +x shards.sh`:

```sh
#!/bin/sh
# shards.sh N: write shards.json with shard numbers 1..N
n=${1:?usage: shards.sh N}
ids=$(seq -s, 1 "$n")
printf '{"shards":[%s]}\n' "$ids" > shards.json
echo "wrote shards.json ($n shards)"
```

Running it with 4 gives the output above. Python's parser rejects the file
too:

```console
$ python3 -m json.tool shards.json; echo "exit $?"
Expecting value: line 1 column 20 (char 19)
exit 1
```

## What macOS `seq -s` prints

`od -c` shows every byte:

```console
$ seq -s, 1 4 | od -c
0000000    1   ,   2   ,   3   ,   4   ,
0000010
$ seq -s ' ' 1 4 | od -c
0000000    1       2       3       4
0000010
$ seq 1 4 | od -c
0000000    1  \n   2  \n   3  \n   4  \n
0000010
```

The separator is written after **every** number, the last one included,
and nothing else follows. With the default separator (`\n`) that is
exactly the normal one-number-per-line output, which is why it looks
right until you change `-s`. With `-s ' '` the last character is a space
and there is no newline at the end.

The man page on this Mac says "Use string to separate numbers". The
binary is `/usr/bin/seq` from shell_cmds-329 (`what /usr/bin/seq`).
GNU coreutils `seq` is documented to print the separator only *between*
numbers and to end with a newline; I did not test GNU seq for this post.

`-t` (terminator) does not take the comma away — it adds after it:

```console
$ seq -s, -t '\n' 1 4 | od -c
0000000    1   ,   2   ,   3   ,   4   ,  \n
0000011
$ seq -s, -t '' 1 4 | od -c
0000000    1   ,   2   ,   3   ,   4   ,
0000010
```

## Where the trailing comma breaks things

Not only JSON. An SQL list fails loudly:

```console
$ sqlite3 :memory: "select 2 in ($(seq -s, 1 4));"; echo "exit $?"
Error: in prepare, near ")": syntax error
  select 2 in (1,2,3,4,);
                       ^--- error here
exit 1
```

`cut -f` fails with a message that points the wrong way — there is no
zero in the list, only an empty last item:

```console
$ printf 'a\tb\tc\td\te\n' | cut -f "$(seq -s, 2 4)"; echo "exit $?"
cut: [-bcf] list: values may not include zero
exit 1
```

Splitting the string on commas does **not** fail. It gives one extra,
empty item and exit 0:

```console
$ jq -nc --arg ids "$(seq -s, 1 4)" '$ids | split(",")'; echo "exit $?"
["1","2","3","4",""]
exit 0
```

The missing newline is quiet too. Written to a file, the list is not
a line as far as `wc -l` and `read` are concerned, and the loop never
runs:

```console
$ seq -s ' ' 1 4 > ids.txt; wc -l < ids.txt
       0
$ while read -r id; do echo "job $id"; done < ids.txt; echo "exit $?"
exit 0
```

(`read` does fill `id` with the text, but returns 1 at end of file
without a newline, so the body is skipped.)

## Fix: one number per line, then join

Let `seq` print its default output and join the lines with `paste`. On
macOS `paste` needs `-` for standard input
([more on that here](/2026/11/macos-paste-sd-usage-paste-s-d-delimiters-file-join-lines-comma/)):

```console
$ seq 1 4 | paste -sd, -
1,2,3,4
$ seq 1 4 | paste -sd, - | od -c
0000000    1   ,   2   ,   3   ,   4  \n
0000010
```

Separator only between numbers, and a newline at the end. (`paste -d`
takes single characters; for ", " join with `,` and change it with
`sed` afterwards — see the paste post.)

If you already have the string, cut one trailing comma off with the
shell. This is a no-op when there is no comma, so it is safe if the same
script also runs where seq does not add one:

```console
$ ids=$(seq -s, 1 4); echo "${ids%,}"
1,2,3,4
```

## Two more macOS `seq` surprises in the same script

**`seq 1 0` counts down.** With N = 0 the broken script writes two
shards:

```console
$ ./shards.sh 0; echo "exit $?"
wrote shards.json (0 shards)
exit 0
$ cat shards.json
{"shards":[1,0,]}
$ seq 1 0
1
0
```

The man page here: "When first is larger than last, the default incr is
-1." Giving the step explicitly turns that into an error instead
(`seq 1 1 0` → "seq: needs negative decrement", exit 1), but inside
`$(...)` an error just leaves an empty string, so check N yourself.

**Past 999999 the numbers turn into `1e+06`.** The default format is
`%g`:

```console
$ seq 999998 1000005
999998
999999
1e+06
1e+06
1e+06
1e+06
1e+06
1.00000e+06
```

Eight lines, but only two usable numbers. (Why the last one is
`1.00000e+06` I did not trace.) `-f %.0f` prints whole numbers:

```console
$ seq -f %.0f 999998 1000005
999998
999999
1000000
1000001
1000002
1000003
1000004
1000005
```

I checked `%.0f` only up to 1000005 here.

## The fixed script

```sh
#!/bin/sh
# shards.sh N: write shards.json with shard numbers 1..N
n=${1:?usage: shards.sh N}
case $n in
  *[!0-9]*|0*) echo "shards.sh: N must be a whole number from 1 up" >&2; exit 1 ;;
esac
ids=$(seq -f %.0f 1 "$n" | paste -sd, -)
printf '{"shards":[%s]}\n' "$ids" > shards.json.tmp
if ! jq -e --argjson n "$n" '.shards | length == $n' shards.json.tmp > /dev/null; then
  echo "shards.sh: bad shards.json.tmp" >&2
  exit 1
fi
mv shards.json.tmp shards.json
echo "wrote shards.json ($n shards)"
```

- `${1:?}` stops on a missing or empty N; the `case` rejects
  non-numeric, `0` and leading zeros, so `seq` never counts down.
- `-f %.0f` keeps large numbers whole; `paste -sd, -` joins without a
  trailing comma.
- jq checks that the file parses **and** has exactly N entries before it
  replaces the old `shards.json`. If that check fails, the script exits 1
  before the `mv`, so the old file stays (the bad `shards.json.tmp` is
  left for you to look at). (`jq` is `/usr/bin/jq` on this Mac;
  `python3 -m json.tool` works as a parse-only check.)

Saved as `shards.sh` over the old one:

```console
$ ./shards.sh 4; echo "exit $?"
wrote shards.json (4 shards)
exit 0
$ cat shards.json
{"shards":[1,2,3,4]}
$ ./shards.sh 0; echo "exit $?"
shards.sh: N must be a whole number from 1 up
exit 1
$ ./shards.sh 1000005; echo "exit $?"
wrote shards.json (1000005 shards)
exit 0
$ jq '.shards[-3:]' -c shards.json
[1000003,1000004,1000005]
```

When you are done: `cd; rm -r "$T"`.

## Checklist

- macOS `seq -s X` writes X after every number, including the last, and
  no final newline: `seq -s, 1 4` → `1,2,3,4,`.
- `-t` adds a terminator after that comma; it does not replace it.
- The trailing comma breaks JSON (jq exit 5, "Expected another array
  element"), SQL `IN (…)`, and `cut -f` ("values may not include zero");
  splitting on `,` gives a silent empty last item.
- Without the final newline, `wc -l` says 0 and `while read` skips the
  line.
- Fix: `seq 1 "$n" | paste -sd, -`, or `${ids%,}` on a string you already
  have.
- `seq 1 0` prints 1 and 0 here; check N before calling seq.
- Above 999999 the default `%g` prints `1e+06`; use `seq -f %.0f`.
- Validate generated JSON (`jq -e`) before replacing the old file.

Related: [macOS `paste -sd,` usage error](/2026/11/macos-paste-sd-usage-paste-s-d-delimiters-file-join-lines-comma/).

*Tested on 2026-12-06 on macOS 26.5.2 (Apple silicon) with `/usr/bin/seq`
(shell_cmds-329 per `what /usr/bin/seq`), `/usr/bin/paste`, `/usr/bin/cut`,
`/usr/bin/jq` 1.7.1-apple, `/usr/bin/sqlite3` 3.51.0, `/usr/bin/python3`
3.8.2, and `/bin/sh` (bash 3.2.57) for the scripts; console commands run by
an interactive zsh 5.9 (`zsh -f -i`, commands fed on stdin) started with
`env -i`, `PATH=/usr/bin:/bin:/usr/sbin:/sbin` and `TZ=UTC`, in a fresh
`mktemp -d` folder. Not tested: GNU coreutils seq (Linux or Homebrew
`gseq`), older macOS versions, Intel Macs.*
