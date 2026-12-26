---
title: "macOS bash exits 0 after \"unbound variable\": `set -euo pipefail` plus `trap ... EXIT` reports success (bash 3.2)"
description: >-
  In the /bin/bash 3.2.57 that ships with macOS, a script with set -e and an
  EXIT trap that dies of "unbound variable", "${x:?...}" or "bad substitution"
  exits 0, so "deploy.sh && echo ok" says ok although nothing was deployed.
  $? inside the trap is 0 too. Avoid the empty-array error with
  ${a[@]+"${a[@]}"}, and have the trap fail unless the script reached its end.
date: 2026-12-26
tags: [macos, bash, set-u, set-e, trap, exit-status, unbound-variable, shell]
---

A deploy script stops half way with `unbound variable`, and the command after `&&`
runs as if it had worked:

```console
$ ./deploy.sh && echo "release ok"; echo "exit $?"
./deploy.sh: line 12: extra[@]: unbound variable
release ok
exit 0
$ cat site/index.html
old page
```

Nothing was copied, and the exit status is 0. This is the `/bin/bash` that
ships with macOS (3.2.57), with `set -e` on and an `EXIT` trap in the script.

## Reproduce

In a scratch folder, make a source page and an old deployed one:

```console
$ mkdir src site
$ echo "new page, version 2" > src/index.html
$ echo "old page" > site/index.html
```

Save this as `deploy.sh` and `chmod +x` it:

```bash
#!/bin/bash
# usage: deploy.sh [--delete]
set -euo pipefail

tmp=$(mktemp -d)
trap 'rm -rf "$tmp"' EXIT

extra=()
if [ "${1:-}" = "--delete" ]; then extra+=(--delete); fi

cp -R src/. "$tmp/"
rsync -rlt "${extra[@]}" "$tmp/" site/
echo "deployed"
```

It uses `rsync -rlt` rather than `-a` on purpose. `-a` also copies permissions,
and `mktemp -d` makes a folder that only its owner can enter: when I ran this
with `-a`, `site/` went from `drwxr-xr-x` to `drwx------`.

Run it the usual way, without the optional flag:

```console
$ ./deploy.sh && echo "release ok"; echo "exit $?"
./deploy.sh: line 12: extra[@]: unbound variable
release ok
exit 0
$ cat site/index.html
old page
```

With `--delete` the array is not empty, and the same script works:

```console
$ ./deploy.sh --delete; echo "exit $?"
deployed
exit 0
$ cat site/index.html
new page, version 2
```

So the failing path is the ordinary one with no options. The empty array
being "unbound" is a known trait of bash 3.2 with `set -u` (I mentioned it in
[the post about `rm` with an empty variable](/2026/10/shell-rm-empty-variable-deletes-from-root-set-u-colon-question/)).
The part that hurts is the `exit 0`.

## Which combination gives exit 0

This script runs the same failing line under different options, with and
without an `EXIT` trap. Save it as `matrix.sh`:

```bash
#!/bin/bash
# prints the exit status of a script that dies on an expansion error
cd "$(mktemp -d)" || exit 2
for line in 'echo "$nope"' ': "${1:?usage}"' 's=a; echo "${s^^}"'; do
  for opts in -u -e -eu; do
    for trap_line in '' 'trap true EXIT'; do
      printf '%s\n' "set $opts" "$trap_line" "$line" > t.sh
      /bin/bash t.sh >/dev/null 2>&1
      printf '%-22s set %-4s %-15s exit %s\n' "$line" "$opts" "$trap_line" "$?"
    done
  done
done
rm t.sh
dir=$PWD; cd / && rmdir "$dir"
```

```console
$ bash matrix.sh
echo "$nope"           set -u                   exit 1
echo "$nope"           set -u   trap true EXIT  exit 1
echo "$nope"           set -e                   exit 0
echo "$nope"           set -e   trap true EXIT  exit 0
echo "$nope"           set -eu                  exit 1
echo "$nope"           set -eu  trap true EXIT  exit 0
: "${1:?usage}"        set -u                   exit 1
: "${1:?usage}"        set -u   trap true EXIT  exit 1
: "${1:?usage}"        set -e                   exit 1
: "${1:?usage}"        set -e   trap true EXIT  exit 0
: "${1:?usage}"        set -eu                  exit 1
: "${1:?usage}"        set -eu  trap true EXIT  exit 0
s=a; echo "${s^^}"     set -u                   exit 1
s=a; echo "${s^^}"     set -u   trap true EXIT  exit 1
s=a; echo "${s^^}"     set -e                   exit 1
s=a; echo "${s^^}"     set -e   trap true EXIT  exit 0
s=a; echo "${s^^}"     set -eu                  exit 1
s=a; echo "${s^^}"     set -eu  trap true EXIT  exit 0
```

In these runs:

- Without a trap, the status was never wrongly 0 (the `echo "$nope"` rows
  under `set -e` alone are correct: without `-u` an unset variable is not an
  error).
- With `trap true EXIT`, `set -e` plus an expansion error gave **exit 0**:
  `unbound variable` (with `-u`), `${1:?usage}`, and `bad substitution`
  (`${s^^}` is bash 4 syntax).
- With `set -u` but no `-e`, the status stayed 1.

`${x:?}` on a named variable behaves like `${1:?}`, whether the variable is
empty or unset:

```console
$ for sh in /bin/bash /bin/sh; do $sh -c 'set -e; trap true EXIT; x=""; : "${x:?is empty}"' 2>/dev/null; echo "$sh empty: $?"; $sh -c 'set -e; trap true EXIT; unset x; : "${x:?is empty}"' 2>/dev/null; echo "$sh unset: $?"; done
/bin/bash empty: 0
/bin/bash unset: 0
/bin/sh empty: 0
/bin/sh unset: 0
```

The trap does not have to do anything: `true` is enough. An ordinary failing
command is not affected:

```console
$ /bin/bash -c 'set -eu; trap true EXIT; false'; echo "exit $?"
exit 1
$ /bin/bash -c 'set -eu; trap true EXIT; cd /no/such/dir' 2>/dev/null; echo "exit $?"
exit 1
```

`/bin/sh` on this Mac is the same bash, and it does it too. On the same
machine, `/bin/zsh` and `/bin/dash` did not:

```console
$ for sh in /bin/bash /bin/sh /bin/zsh /bin/dash; do $sh -c 'set -eu; trap true EXIT; echo "$nope"' 2>/dev/null; echo "$sh: $?"; done
/bin/bash: 0
/bin/sh: 0
/bin/zsh: 1
/bin/dash: 2
```

## Saving `$?` in the trap does not help

The usual way to keep a status through a cleanup trap is `status=$?` on its
first line. Here there is nothing to keep, because `$?` is already 0 when the
trap starts:

```console
$ /bin/bash -c 'set -eu; trap "echo trap sees status \$?" EXIT; echo "$nope"'; echo "exit $?"
/bin/bash: nope: unbound variable
trap sees status 0
exit 0
```

## Fix 1: do not trip over the empty array

`${extra[@]+"${extra[@]}"}` expands to nothing when the array is empty, and to
the elements, each still one word, when it is not:

```console
$ /bin/bash -c 'set -u; a=(); printf "<%s>\n" start ${a[@]+"${a[@]}"} end'
<start>
<end>
$ /bin/bash -c 'set -u; a=("two words" x); printf "<%s>\n" start ${a[@]+"${a[@]}"} end'
<start>
<two words>
<x>
<end>
```

In `deploy.sh` the line becomes:

```bash
rsync -rlt ${extra[@]+"${extra[@]}"} "$tmp/" site/
```

This removes one cause. A typo in a variable name later in the same script
would still exit 0.

## Fix 2: make the trap fail unless the script finished

Since `$?` cannot be trusted here, keep your own flag. Set it on the last line,
and let the trap turn "status 0 but not finished" into 1. Save as `guard.sh`
and `chmod +x` it; the `case` is only there to try each way of ending:

```bash
#!/bin/bash
set -euo pipefail

finished=0
tmp=$(mktemp -d)
cleanup() {
  status=$?
  rm -rf "$tmp"
  if [ "$finished" -ne 1 ] && [ "$status" -eq 0 ]; then
    echo "$0: stopped before the end" >&2
    status=1
  fi
  exit "$status"
}
trap cleanup EXIT

case ${1:-ok} in
  ok)      echo "work done" ;;
  unbound) echo "$nope" ;;
  usage)   : "${2:?missing DIR}" ;;
  badsub)  s=a; echo "${s^^}" ;;
  fail)    /bin/sh -c 'exit 23' ;;
  early)   echo "nothing to do"; finished=1; exit 0 ;;
esac

finished=1
```

```console
$ for c in ok unbound usage badsub fail early; do ./guard.sh $c; echo "$c -> exit $?"; done
work done
ok -> exit 0
./guard.sh: line 19: nope: unbound variable
./guard.sh: stopped before the end
unbound -> exit 1
./guard.sh: line 20: 2: missing DIR
./guard.sh: stopped before the end
usage -> exit 1
./guard.sh: line 21: ${s^^}: bad substitution
./guard.sh: stopped before the end
badsub -> exit 1
fail -> exit 23
nothing to do
early -> exit 0
```

Success stays 0, the three expansion errors become 1, and a real failure keeps
its own status (23). One rule comes with it: every intentional `exit 0` before
the last line needs `finished=1` first, as in the `early` branch, or it is
reported as a failure.

For `deploy.sh`, that means replacing its `trap` line with `finished=0`, the
`cleanup` function and `trap cleanup EXIT`, and adding `finished=1` after
`echo "deployed"`.

## Checklist

- macOS `/bin/bash` is 3.2.57. The first line of a script decides which bash
  runs it when you start it as `./deploy.sh` (check with `head -1 deploy.sh`).
  To see the version from inside, add `echo "$BASH_VERSION" >&2` to the
  script.
- `set -e` + an `EXIT` trap + `unbound variable`, `${x:?}` or
  `bad substitution` = exit status 0 here. `$?` in the trap is 0 too.
- So `script && next` runs `next` as after a success. Look for the message on
  stderr.
- Empty array under `set -u`: `${a[@]+"${a[@]}"}`.
- With an `EXIT` trap, set a `finished=1` flag on the last line and fail if it
  is missing.

*Tested on macOS 26.5.2 (Apple silicon) with `/bin/bash` and `/bin/sh` (GNU
bash 3.2.57(1)-release), `/bin/zsh` 5.9, `/bin/dash` and the system `rsync`
(openrsync). Not tested: any newer bash (Homebrew or Linux), Intel Macs, traps
on signals, and running under launchd or cron. The bash [CHANGES file](https://tiswww.case.edu/php/chet/bash/CHANGES) lists,
under bash 4.4, that `${a[@]}` on an empty array no longer is an unbound variable
error; I did not run that version.*
