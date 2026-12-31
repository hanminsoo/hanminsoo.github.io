---
title: "macOS `sort -u` / `uniq` can remove lines that are different (emoji, Korean, Japanese, Greek), exit 0"
description: "In UTF-8 locales such as en_US, macOS uniq can count different non-ASCII lines as one, such as a ✅ line and a ❌ line, and exit 0. See what else is affected and the fix."
tags: [macos, shell, unicode, sort]
---

You count lines with `sort file | uniq -c`, or dedupe them with `sort -u`, and lines go
missing. Lines that are clearly different, like `✅ backup` and `❌ backup`, are counted as one.
There is no error and the exit status is 0. On my Mac this happens in 83 of the 84 UTF-8 locales
(all but `C.UTF-8`, counting a locale that merges either of two test pairs), including `en_US.UTF-8`.

**Fix:** run the whole script with `export LC_ALL=C`. Setting it on `sort` alone is not enough.

## Reproduce it

Work in a new, empty folder, so the test files stay away from your own. The second command picks
the locale that shows the problem; it affects only this shell, so close it when you are done.

```console
$ cd "$(mktemp -d)"
$ export LC_ALL=en_US.UTF-8
$ printf '%s\n' '✅ backup' '❌ backup' '✅ backup' '❌ backup' '❌ backup' > status.log
$ /bin/sh -c 'set -eu; sort status.log | uniq -c'; echo "exit $?"
   5 ✅ backup
exit 0
```

Three of those five backups failed, and the report says five succeeded.

The same with words. This list has two names, each twice:

```console
$ printf '%s\n' 포도 사과 포도 사과 > fruit.txt
$ sort fruit.txt
포도
사과
포도
사과
$ sort fruit.txt | uniq -c
   4 포도
$ sort -u fruit.txt
포도
```

`sort` did not even put the equal lines next to each other: to it, all four were equal.

Not every pair of different lines is merged. Here `포도` disappears, but the shorter `귤` and
the longer `바나나` stay:

```console
$ printf '%s\n' 사과 포도 바나나 귤 | sort -u
귤
사과
바나나
```

Some other scripts, one pair per line. `1` means the two were merged into one line:

```console
$ for pair in 'りんご みかん' 'ア イ' 'Ω λ' 'Ж Я' '🍎 🍌' '→ ←' 'é e' 'a b'; do echo "$pair:" $(echo "$pair" | tr ' ' '\n' | sort -u | wc -l); done
りんご みかん: 1
ア イ: 1
Ω λ: 1
Ж Я: 1
🍎 🍌: 1
→ ←: 1
é e: 2
a b: 2
```

## It is not only sort and uniq

`comm` reports that nothing is new, `join` joins two different keys, and `awk` says two
different strings are equal:

```console
$ echo 사과 > old.txt; echo 포도 > new.txt
$ comm -13 old.txt new.txt; echo "exit $?"
exit 0
$ echo '사과 red' > color.txt; echo '포도 4000' > price.txt
$ join color.txt price.txt; echo "exit $?"
사과 red 4000
exit 0
$ awk 'BEGIN { print ("✅" == "❌") }'
1
```

In the same shell, these did tell them apart:

```console
$ [ ✅ = ❌ ]; echo "exit $?"
exit 1
$ grep -xF '❌ backup' status.log | wc -l
       3
$ awk '!seen[$0]++' status.log
✅ backup
❌ backup
$ python3 -c 'print(len(set(open("status.log", encoding="utf-8"))))'
2
```

## How much text is affected

To measure it, save this as `chars.py` in the test folder. It writes one line per letter,
number, punctuation mark and symbol that Python knows, up to U+2FFFF:

```python
import unicodedata

with open("chars.txt", "w", encoding="utf-8") as out:
    for code in range(0x21, 0x30000):
        if unicodedata.category(chr(code))[0] in "LNPS":
            out.write(chr(code) + "\n")
```

Every line in the file is different, so a correct `sort -u` keeps all of them:

```console
$ python3 chars.py; wc -l < chars.txt
  135481
$ for l in C C.UTF-8 ko_KR.UTF-8 ja_JP.UTF-8 en_US.UTF-8; do echo $l $(LC_ALL=$l sort -u chars.txt | wc -l); done
C 135481
C.UTF-8 135481
ko_KR.UTF-8 19722
ja_JP.UTF-8 7456
en_US.UTF-8 1408
```

Now two pairs in every UTF-8 locale on the system. The first column is the number of lines
`uniq` keeps from `✅`, `❌`; the second is the same for `사과`, `포도`. The right answer is
`2 2`:

```console
$ for l in $(locale -a | grep 'UTF-8'); do echo $(printf '✅\n❌\n' | LC_ALL=$l uniq | wc -l) $(printf '사과\n포도\n' | LC_ALL=$l uniq | wc -l) $l; done > locales.txt
$ awk '{ print $1, $2 }' locales.txt | LC_ALL=C sort | LC_ALL=C uniq -c
  82 1 1
   1 1 2
   1 2 2
$ grep ' 2 ' locales.txt | LC_ALL=C sort
1 2 ko_KR.UTF-8
2 2 C.UTF-8
```

So a Korean locale keeps those two Korean words apart and still merges the emoji. Run `locale`
to see what your shell uses, and check inside the script or job too: a test LaunchAgent in
[the post about `expr length`](/2026/12/macos-expr-length-syntax-error-string-length-check-passes-exit-0/)
printed `LANG=""`. With no locale set, these tools behave as in `C` and do not show the problem,
so the same script can give one number in your terminal and another in a job:

```console
$ /bin/sh -c 'printf "✅\n❌\n" | sort -u | wc -l'
       1
$ env -i /bin/sh -c 'printf "✅\n❌\n" | sort -u | wc -l'
       2
```

## Check your own file

Count the unique lines both ways. This only reads the file:

```console
$ sort -u status.log | wc -l; LC_ALL=C sort -u status.log | wc -l
       1
       2
```

If the two numbers differ, `sort -u` in your locale is dropping lines from that file.

If an earlier `sort -u` result replaced a file and you have a backup, do not compare the two in
the same locale. Here `deduped.txt` is such a result, and `fruit.txt` plays the backup:

```console
$ sort -u fruit.txt > deduped.txt
$ comm -23 <(sort -u fruit.txt) <(sort -u deduped.txt); echo "exit $?"
exit 0
$ t=$(mktemp -d) && LC_ALL=C sort -u fruit.txt > "$t/backup" && LC_ALL=C sort -u deduped.txt > "$t/now" && LC_ALL=C comm -23 "$t/backup" "$t/now"
사과
```

The first comparison shows nothing missing. With `LC_ALL=C` on both `sort` and `comm`, the lost
line shows up. The two files are only read; the sorted copies go into a new temporary folder.

## Fix it

`LC_ALL=C` makes these tools compare bytes. Export it at the top of the script, so every
command gets it. That includes commands that have nothing to do with sorting (see below).

```console
$ export LC_ALL=C
$ sort status.log | uniq -c
   2 ✅ backup
   3 ❌ backup
$ sort fruit.txt | uniq -c
   2 사과
   2 포도
$ comm -13 old.txt new.txt
포도
$ join color.txt price.txt; echo "exit $?"
exit 0
$ awk 'BEGIN { print ("✅" == "❌") }'
0
$ sort -u chars.txt | wc -l
  135481
```

## Three ways the fix goes wrong

**Only on `sort`.** The setting applies to one command, and `uniq` still merges:

```console
$ export LC_ALL=en_US.UTF-8
$ LC_ALL=C sort status.log | uniq -c
   5 ✅ backup
```

**`LC_COLLATE=C` while `LC_ALL` is set.** `LC_ALL` wins, so this changes nothing:

```console
$ LC_COLLATE=C sort -u status.log
✅ backup
```

**Forgetting what else `C` changes.** Sort order becomes byte order, so capitals come first,
`wc -m` counts bytes instead of characters, and `tr` leaves `ÄÖ` in upper case:

```console
$ printf '%s\n' a B b A | sort | tr '\n' ' '; echo
a A b B 
$ printf '%s\n' a B b A | LC_ALL=C sort | tr '\n' ' '; echo
A B a b 
$ printf 'é\n' | wc -m
       2
$ printf 'é\n' | LC_ALL=C wc -m
       3
$ printf 'ÄÖ\n' | tr '[:upper:]' '[:lower:]'
äö
$ printf 'ÄÖ\n' | LC_ALL=C tr '[:upper:]' '[:lower:]'
ÄÖ
```

`cut -c` counts bytes too. It can cut a character in half and leave invalid UTF-8:

```console
$ echo 사과나무 | cut -c 1-2
사과
$ echo 사과나무 | LC_ALL=C cut -c 1-2 | od -An -tx1
           ec  82  0a                                                    

$ echo 사과나무 | LC_ALL=C cut -c 1-2 | iconv -f UTF-8 -t UTF-8 >/dev/null; echo "exit $?"
iconv: iconv(): Illegal byte sequence
exit 1
```

If your script has a command like this, `C.UTF-8` cut it correctly on this Mac:

```console
$ echo 사과나무 | LC_ALL=C.UTF-8 cut -c 1-2
사과
```

Byte comparison also keeps apart two spellings of the same visible character. Here `é` is
written once as one code point and once as `e` plus a combining accent:

```console
$ printf '\303\251\ne\314\201\n' | LC_ALL=C sort -u | wc -l
       2
```

If your script needs character-aware behavior, `C.UTF-8` also kept the lines apart here:

```console
$ LC_ALL=C.UTF-8 sort status.log | LC_ALL=C.UTF-8 uniq -c
   2 ✅ backup
   3 ❌ backup
$ printf 'é\n' | LC_ALL=C.UTF-8 wc -m
       2
$ printf 'ÄÖ\n' | LC_ALL=C.UTF-8 tr '[:upper:]' '[:lower:]'
äö
$ printf '%s\n' a B b A | LC_ALL=C.UTF-8 sort | tr '\n' ' '; echo
A B a b 
```

The last line shows that its sort order was byte order too. With it, `comm` and `join` also told
the two words apart, and `awk` the two emoji:

```console
$ LC_ALL=C.UTF-8 comm -13 old.txt new.txt
포도
$ LC_ALL=C.UTF-8 join color.txt price.txt; echo "exit $?"
exit 0
$ LC_ALL=C.UTF-8 awk 'BEGIN { print ("✅" == "❌") }'
0
```

I only tried `C.UTF-8` on the macOS version below. On another system, check that
`locale -a` lists it.

## Checklist

- [ ] Run `locale` where the script runs.
- [ ] Look for `uniq`, `sort -u`, `comm`, `join` and awk `==` on text that is not plain ASCII.
- [ ] Put `export LC_ALL=C` (or `C.UTF-8`) at the top, not on a single command of a pipeline.
- [ ] Compare `sort -u file | wc -l` with `LC_ALL=C sort -u file | wc -l`.
- [ ] If an earlier result replaced the original file, compare it with a backup, with
      `LC_ALL=C` on both `sort` and `comm`.

Tested on macOS 26.5.2 (Apple silicon) with the system `sort` (2.3-Apple), `uniq`, `comm`,
`join`, `awk`, `tr` and `cut`, and `python3` 3.8.2. The console commands in this post were replayed in
zsh 5.9 and in `/bin/bash` 3.2.57, with the output shown here in both. Other macOS versions and
Linux were not tested.
