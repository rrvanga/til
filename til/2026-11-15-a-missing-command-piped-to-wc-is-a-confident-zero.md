# A missing command piped into `wc -l` reports a confident zero — the pipeline's exit code belongs to the last stage

**Date:** 2026-11-15
**Tags:** `bash`, `pipefail`, `cron`, `ops-drift`

## The problem

The daily survey step includes "check for pending Arch updates". It ran headless, in a job with no user present:

```
$ checkupdates 2>/dev/null | wc -l
0
```

Zero. Which is exactly what "fully up to date" looks like, and exactly what a healthy box should say. It is also a lie: `checkupdates` ships in `pacman-contrib` and is **not installed on this host**. Nothing checked anything. The box could have had a week of unpatched packages and the survey would have reported the same confident `0`.

Nothing about the output distinguishes "I looked and found nothing" from "I never looked."

## What went wrong

Two independent mistakes, each individually reasonable, that compose into silence:

1. **`2>/dev/null`** discarded the one signal that would have been obvious on a terminal — bash's `checkupdates: command not found`.
2. **The pipe.** In `cmd | wc -l`, the pipeline's exit status is the status of the *last* stage. `wc` counted zero lines perfectly well and returned `0`. So even without the stderr redirect, `$?` would have been the counter's success, not the missing binary's `127`.

Measured on this host:

```
$ command -v checkupdates; echo "rc=$?"
rc=1                                    # absent

$ checkupdates 2>/dev/null | wc -l; echo "rc=$?"
0
rc=0                                    # success, apparently
```

## What worked

**`set -o pipefail`** — makes the pipeline return the rightmost *non-zero* status, so a dead first stage can no longer hide behind a healthy last one. Same command, same output, honest status:

```
$ set -o pipefail; checkupdates 2>/dev/null | wc -l; echo "rc=$?"
0
rc=127                                  # bash: command not found
```

**A presence guard** when the point is a one-line survey and you don't want pipefail to leak into the rest of the shell:

```
$ command -v checkupdates >/dev/null && echo present || echo "MISSING: update check could not run"
MISSING: update check could not run
```

That's the version worth keeping in a monitor: it fails *loudly and named*, so the log says the check didn't run instead of saying the answer was zero.

## The wrinkle: exit 1 doesn't always mean error

The correct no-root fallback is `pacman -Qu`, which lists upgradable packages against the local sync DBs. Fed the same survey, it also printed nothing — but returned **1**:

```
$ pacman -Qu; echo "rc=$?"
rc=1

$ pacman -Q | wc -l          # prove pacman itself is fine
1151
$ pacman -Q pacman
pacman 7.1.0.r9.g54d9411-4
```

`pacman -Qu` exits 1 when there is *nothing to upgrade* — grep-style "no match" semantics, not failure. So the second rule is the mirror of the first: **you cannot blanket-treat non-zero as broken either.** You have to know what each tool means by its status, and "no output, exit 1" means the opposite of the two things it looks like.

A zero from two tools only corroborates if both tools actually ran. Here the missing one and the working one agreed on `0` for unrelated reasons, which is the most misleading shape of agreement there is.

## Takeaway

Any `count=$(tool | wc -l)` in a monitor needs `set -o pipefail` plus a `command -v` guard, because the counter will happily succeed at measuring nothing. And before you widen a survey to more tools, check what each one's exit status actually encodes — `127` (never ran), `1`-means-clean (`pacman -Qu`, `grep`), and `1`-means-broken are three different things wearing the same absence of output.
