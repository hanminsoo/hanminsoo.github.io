---
title: "macOS `sed: invalid command code ~` — `sed -n '0~3p'` (every Nth line) prints nothing, the sample file ends up empty and the script exits 0"
description: >-
  GNU sed's first~step address (`sed -n '1~2p'`, `'0~3p'`, `'2~3d'`) does not
  exist in macOS sed: it prints "sed: 1: "0~3p": invalid command code ~" and
  exits 1. A script that does `sed -n '0~3p' log > sample.txt` replaces the
  old sample with an empty file and goes on, exit 0. Use awk
  'NR % 3 == 0', or sed -n 'p;n' / 'n;d' for odd and even lines. `2,+1p`
  works on macOS, `2,~4p` does not.
date: 2026-12-12
tags: [macos, sed, shell, bsd, awk]
---

A small script that keeps every third line of a log as a sample, run on a Mac
where `sample.txt` already held an older sample:

```console
$ ./sample.sh n.txt; echo "exit $?"
sed: 1: "0~3p
": invalid command code ~
sampled        0 lines
exit 0
```

An error, then "sampled 0 lines" and exit 0. With stderr thrown away, such as in
cron or a launchd job, the only trace is the count:

```console
$ ./sample.sh n.txt 2>/dev/null; echo "exit $?"
sampled        0 lines
exit 0
```

The script uses `first~step`, a GNU sed address (Linux). macOS sed does not
have it.

## Reproduce

In a scratch folder, with a 7-line input and an old sample:

```console
$ T=$(mktemp -d)
$ cd "$T"
$ seq 1 7 > n.txt
$ printf 'old sample line\n' > sample.txt
```

Save this as `sample.sh`:

```sh
#!/bin/sh
# sample.sh LOG — keep every 3rd line as a sample
sed -n '0~3p' "$1" > sample.txt
echo "sampled $(wc -l < sample.txt) lines"
```

```console
$ chmod +x sample.sh
$ ./sample.sh n.txt; echo "exit $?"
sed: 1: "0~3p
": invalid command code ~
sampled        0 lines
exit 0
$ wc -c < sample.txt
       0
```

Two things went wrong. `sed` failed with exit 1, but the script's last
command is `echo`, so the script exits 0. And the shell had already truncated
`sample.txt` for the `>` redirection before `sed` ran: the old sample is gone,
and the file is empty. Whatever reads `sample.txt` next sees "no data", not
"an error".

`set -e` does catch it, because the failing `sed` is a plain command:

```console
$ sh -e ./sample.sh n.txt; echo "exit $?"
sed: 1: "0~3p
": invalid command code ~
exit 1
```

In a pipeline only `pipefail` (bash, zsh) shows it; the exit status of a
pipeline is otherwise the last command's:

```console
$ bash -c 'set -o pipefail; sed -n "1~2p" n.txt | wc -l; echo "exit $?"'
sed: 1: "1~2p
": invalid command code ~
       0
exit 1
```

Without `pipefail`, that pipeline counts 0 and exits 0 (the exit status of
the last command, `wc`).

## What fails and what works

The same error comes for every `first~step` form: `1~2p`, `0~3p`, `2~3d`.
Related GNU range forms differ:

```console
$ sed -n '2,+1p' n.txt; echo "exit $?"
2
3
exit 0
$ sed -n '2,~4p' n.txt; echo "exit $?"
sed: 1: "2,~4p
": expected context address
exit 1
```

`addr,+N` works in macOS sed; `addr,~N` (up to the next multiple of N) and
`first~step` do not. I did not run GNU sed here (`sed --version` on macOS is
"illegal option -- -"), so what the GNU forms mean comes from its manual.

## Fix: awk for "every Nth"

`NR` is the line number, so `first~step` is a modulo test. All with awk
(macOS `/usr/bin/awk`), on the 7-line file:

| GNU sed | awk | prints |
| --- | --- | --- |
| `sed -n '1~2p'` (odd lines) | `awk 'NR % 2 == 1'` | `1 3 5 7` |
| `sed -n '0~3p'` (every 3rd) | `awk 'NR % 3 == 0'` | `3 6` |
| `sed -n '2~3p'` | `awk 'NR >= 2 && (NR - 2) % 3 == 0'` | `2 5` |

```console
$ awk 'NR % 2 == 1' n.txt | tr '\n' ' '; echo
1 3 5 7
$ awk 'NR >= 2 && (NR - 2) % 3 == 0' n.txt | tr '\n' ' '; echo
2 5
```

For plain odd/even lines sed itself has an old trick that works on macOS
(`n` reads the next line, replacing the current one):

```console
$ sed -n 'p;n' n.txt | tr '\n' ' '; echo
1 3 5 7
$ sed 'n;d' n.txt | tr '\n' ' '; echo
1 3 5 7
$ sed -n 'n;p' n.txt | tr '\n' ' '; echo
2 4 6
```

Odd lines: `p;n` or `n;d`. Even lines: `n;p`.

And write the output so a failure cannot leave an empty file — to a temp
name, then `mv` only if the command succeeded. Save this as `sample-fixed.sh`:

```sh
#!/bin/sh
# sample-fixed.sh LOG — keep every 3rd line as a sample
awk 'NR % 3 == 0' "$1" > sample.tmp || exit 1
mv sample.tmp sample.txt
echo "sampled $(wc -l < sample.txt | tr -d ' ') lines"
```

```console
$ chmod +x sample-fixed.sh
$ ./sample-fixed.sh n.txt; echo "exit $?"
sampled 2 lines
exit 0
$ cat sample.txt
3
6
```

(`wc -l` pads its number with spaces on macOS, hence `tr -d ' '`.) With
`|| exit 1` a failing `awk` stops the script and the old `sample.txt` is
still there.

Clean up:

```console
$ cd /
$ rm -r "${T:?}"
```

## Checklist

- macOS sed has no `first~step` (`1~2p`, `0~3p`, `2~3d`) and no `addr,~N`:
  "invalid command code ~" or "expected context address", exit 1.
  `addr,+N` works.
- `sed … > file` truncates `file` before sed runs: a failed sed leaves an
  empty file, and if the script's last command is something else, it exits 0.
- Every Nth line: `awk 'NR % N == 0'`. Odd lines: `sed -n 'p;n'`. Even
  lines: `sed -n 'n;p'`.
- Write to a temp file, `|| exit 1`, then `mv` — and `set -o pipefail` in
  bash/zsh scripts that pipe `sed`.

Related: [macOS `sed -i`: "command c expects \ followed by text" /
"invalid command code"](/2026/10/macos-sed-i-command-c-expects-invalid-command-code/).

*Tested on 2026-12-12 on macOS 26.5.2 (Apple silicon) with the system
`/usr/bin/sed`, `/usr/bin/awk`, `/usr/bin/wc` and `/bin/sh` (bash 3.2.57);
console commands run in zsh 5.9. Not tested: GNU sed (Linux or Homebrew
`gsed`), other macOS versions, Intel Macs.*
