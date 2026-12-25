---
title: "ffmpeg in a `while read` loop skips files: \"Parse error, at least 3 arguments were expected\" (exit 0) — use `-nostdin`"
description: "ffmpeg reads keyboard commands from stdin, so inside `while read ... done < list.txt` it eats your file list. Lines go missing or lose their first letters, a q cuts an output short, and the status is still 0."
date: 2026-12-25
tags: [ffmpeg, shell, bash, macos]
---

A loop that converts every file in a list skips some of them. The log shows `Enter command: <target>|all <time>|-1 <command>[ <argument>]` and `Parse error, at least 3 arguments were expected`, or `No such file or directory` for a name that has lost its first letters, such as `rt2.wav` instead of `part2.wav`. The list file is fine. ffmpeg is reading it: by default it watches standard input for keys such as `q`, and inside `while read ... done < list.txt` standard input *is* the list.

## Reproduce it

Five 10-minute test tones and a list of them (use an empty scratch folder; the WAVs take about 265 MB, and the copies made further down bring it to about 660 MB):

```console
$ for i in 1 2 3 4 5; do ffmpeg -nostdin -v error -f lavfi -i sine=d=600 clip0$i.wav; done
$ ls clip*.wav > list.txt
$ cat convert.sh
#!/bin/sh
while IFS= read -r f; do
  ffmpeg -v error -y -i "$f" "${f%.wav}.mp3"
done < "$1"
echo "done"
$ sh convert.sh list.txt

Enter command: <target>|all <time>|-1 <command>[ <argument>]

Parse error, at least 3 arguments were expected, only 1 given in string 'lip02.wav'

Enter command: <target>|all <time>|-1 <command>[ <argument>]

Parse error, at least 3 arguments were expected, only 1 given in string 'lip03.wav'

Enter command: <target>|all <time>|-1 <command>[ <argument>]

Parse error, at least 3 arguments were expected, only 1 given in string 'lip05.wav'
done
$ echo $?
0
$ ls *.mp3
clip01.mp3
clip04.mp3
```

Five files in the list, two converted, exit status 0. `-v error` does not hide these messages.

Printing what `read` receives shows where the other three went:

```console
$ rm *.mp3
$ cat show.sh
#!/bin/sh
while IFS= read -r f; do
  echo "read: [$f]"
  ffmpeg -v error -y -i "$f" "${f%.wav}.mp3"
  echo "ffmpeg exit: $?"
done < "$1"
$ sh show.sh list.txt
read: [clip01.wav]

Enter command: <target>|all <time>|-1 <command>[ <argument>]

Parse error, at least 3 arguments were expected, only 1 given in string 'lip02.wav'

Enter command: <target>|all <time>|-1 <command>[ <argument>]

Parse error, at least 3 arguments were expected, only 1 given in string 'lip03.wav'
ffmpeg exit: 0
read: [clip04.wav]

Enter command: <target>|all <time>|-1 <command>[ <argument>]

Parse error, at least 3 arguments were expected, only 1 given in string 'lip05.wav'
ffmpeg exit: 0
```

The loop only ever got lines 1 and 4. While converting `clip01.wav`, ffmpeg took the `c` of the next line as a key press. `c` is one of its keys, as `?` shows:

```console
$ printf '?' | ffmpeg -v error -y -i clip01.wav help.mp3
key    function
?      show this help
+      increase verbosity
-      decrease verbosity
c      Send command to first matching filter supporting it
C      Send/Queue command to all matching filters
h      dump packets/hex press to cycle through the 3 states
q      quit
s      Show QP histogram
```

So `c` opened the filter-command prompt, and the rest of the line, `lip02.wav`, was read as the command. The line was gone before the shell could read it.

## Other first letters, other symptoms

With names that start with `p`, the output shows no prompt. The first characters just disappear from the next line (two here; in one rerun the fourth line arrived as `t4.wav`). `p` is not in the key list above; judging from the output, ffmpeg takes stdin a character at a time as key presses and throws away a key it does not know:

```console
$ rm *.mp3
$ for i in 1 2 3 4 5; do cp clip0$i.wav part$i.wav; done
$ ls part*.wav > parts.txt
$ sh show.sh parts.txt
read: [part1.wav]
ffmpeg exit: 0
read: [rt2.wav]
[in#0 @ 0x600002d2cb00] Error opening input: No such file or directory
Error opening input file rt2.wav.
Error opening input files: No such file or directory
ffmpeg exit: 254
read: [part3.wav]
ffmpeg exit: 0
read: [rt4.wav]
[in#0 @ 0x600001360300] Error opening input: No such file or directory
Error opening input file rt4.wav.
Error opening input files: No such file or directory
ffmpeg exit: 254
read: [part5.wav]
ffmpeg exit: 0
```

The worst case is a line that starts with `q`. The file being converted at that moment is cut short, and ffmpeg reports success:

```console
$ rm *.mp3
$ cp clip01.wav intro.wav
$ cp clip02.wav qa.wav
$ printf 'intro.wav\nqa.wav\n' > talk.txt
$ sh show.sh talk.txt
read: [intro.wav]
ffmpeg exit: 0
read: [a.wav]
[in#0 @ 0x600001adc300] Error opening input: No such file or directory
Error opening input file a.wav.
Error opening input files: No such file or directory
ffmpeg exit: 254
$ ffmpeg -nostdin -i intro.mp3 2>&1 | grep Duration
  Duration: 00:03:49.72, start: 0.025057, bitrate: 64 kb/s
```

`intro.wav` is 10 minutes long. `intro.mp3` stops at 3:49 (between about 2:56 and 4:12 over repeated runs), with exit status 0. The only error is about the *next* file.

How much gets eaten depends on how long each conversion runs (about 1.6 s per file here), so which lines break can differ on your machine, or between runs. With short test files (20 s of audio each), all five converted in five runs out of five. A quick test with tiny inputs can pass while the real job fails.

Running `convert.sh` with `sh -e`, `bash` or `zsh`, or feeding the loop with `cat list.txt | while ...`, also lost files and returned 0 here.

## The fix: `-nostdin`

```console
$ rm *.mp3
$ cat fixed.sh
#!/bin/sh
while IFS= read -r f; do
  echo "read: [$f]"
  ffmpeg -nostdin -v error -y -i "$f" "${f%.wav}.mp3" || exit 1
done < "$1"
echo "done"
$ sh fixed.sh list.txt
read: [clip01.wav]
read: [clip02.wav]
read: [clip03.wav]
read: [clip04.wav]
read: [clip05.wav]
done
$ ls *.mp3
clip01.mp3
clip02.mp3
clip03.mp3
clip04.mp3
clip05.mp3
```

The [ffmpeg documentation](https://ffmpeg.org/ffmpeg.html) says of `-stdin`: "Enable interaction on standard input. On by default unless standard input is used as an input. To explicitly disable interaction you need to specify `-nostdin`." It adds that `ffmpeg ... < /dev/null` has roughly the same result. `< /dev/null` on the ffmpeg line also converted all five files in my test.

### Reading the list on fd 3 is not enough on its own

A common answer is to move the list to another file descriptor. That protects the list, but ffmpeg still reads whatever the script's standard input is:

```console
$ rm *.mp3
$ cat fd3.sh
#!/bin/sh
while IFS= read -r f <&3; do
  ffmpeg -v error -y -i "$f" "${f%.wav}.mp3"
done 3< "$1"
$ printf 'q' | sh fd3.sh list.txt
$ ls *.mp3
clip01.mp3
clip02.mp3
clip03.mp3
clip04.mp3
clip05.mp3
$ ffmpeg -nostdin -i clip01.mp3 2>&1 | grep Duration
  Duration: 00:04:11.56, start: 0.025057, bitrate: 64 kb/s
$ ffmpeg -nostdin -i clip02.mp3 2>&1 | grep Duration
  Duration: 00:10:00.03, start: 0.025057, bitrate: 64 kb/s
```

All the files are there, but a single `q` arriving on stdin cut the first one short, silently (between about 3:07 and 4:12 of 10:00 over my runs). Use `-nostdin` even if you use fd 3.

## Without `-y`, the overwrite question eats a line too

If an output file already exists and you did not pass `-y`, ffmpeg asks a question, and the answer comes from your list:

```console
$ rm *.mp3
$ touch clip01.mp3
$ cat noy.sh
#!/bin/sh
while IFS= read -r f; do
  ffmpeg -v error -i "$f" "${f%.wav}.mp3"
done < "$1"
echo "done"
$ sh noy.sh list.txt
File 'clip01.mp3' already exists. Overwrite? [y/N] Not overwriting - exiting
Error opening output file clip01.mp3.

Enter command: <target>|all <time>|-1 <command>[ <argument>]

Parse error, at least 3 arguments were expected, only 1 given in string 'lip04.wav'

Enter command: <target>|all <time>|-1 <command>[ <argument>]

Parse error, at least 3 arguments were expected, only 1 given in string 'lip05.wav'
done
$ echo $?
0
$ ls *.mp3
clip01.mp3
clip03.mp3
$ wc -c clip01.mp3
       0 clip01.mp3
```

`clip02.wav` went into the answer. `-nostdin` stops the question, but check what your build returns when it refuses to overwrite. Mine returns 0:

```console
$ ffmpeg -nostdin -v error -i clip02.wav clip01.mp3
File 'clip01.mp3' already exists. Exiting.
Error opening output file clip01.mp3.
$ echo $?
0
```

So with this build `|| exit 1` does not catch a skipped output. Decide up front: `-y` to overwrite, or test `[ -e "$out" ]` yourself and handle that case.

## Checklist

- Every `ffmpeg` in a script, loop, cron job or background job: add `-nostdin`.
- Search your scripts for `while read` loops that call `ffmpeg`, directly or through another script or function.
- After a batch, compare the number of outputs with the number of list lines, and compare durations. Exit status 0 was not proof here.

---

*Tested on macOS 26.5.2 (Apple silicon), `/bin/sh` (bash 3.2.57), zsh 5.9, and a static ffmpeg 7.1 binary from the `imageio-ffmpeg` Python package (not a Homebrew build). Linux and other ffmpeg versions were not tested.*
