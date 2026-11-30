# `mktemp "$DST.XXXXXX"` produces litter your `*.tmp.*` gitignore rule can't see — put the token in the name

**Date:** 2026-11-30
**Tags:** `bash`, `git`, `mktemp`, `ops-drift`

## The problem

A reconciler script copies a tracked file into place crash-safely: write a temp
file in the destination's own directory, then `mv` it over the target. The
`.gitignore` already had a rule `*.tmp.*` for exactly this kind of leftover, and
the test harness asserted "no temp litter" with `find scripts -name "$FIX.tmp.*"`.

The temp file was created as `mktemp "$DST.XXXXXX"`, which yields
`scripts/check.sh.Ab12Cd`. That name matches *neither* — the ignore rule wants a
literal `.tmp.` token, and the harness probe greps for one too. So the two safety
nets were both decorative. A `SIGKILL` between `mktemp` and `mv` (the exact case
the crash-safety code exists for) leaves a file that:

1. shows up as `??` in `git status --porcelain`, so the next run's dirty-worktree
   pre-check refuses and a human has to clear it, and
2. slips past the harness assertion that was written to catch it.

## What I tried

In a throwaway repo with the same ignore rule, create both variants and ask git
what it thinks. Note that `git check-ignore` exits non-zero when nothing matches,
so a bare `&&` chain silently reports nothing instead of reporting "not ignored":

```bash
mkdir -p scripts && printf '*.tmp.*\n' > .gitignore
A=$(mktemp scripts/check.sh.XXXXXX)
B=$(mktemp scripts/check.sh.tmp.XXXXXX)
git status --porcelain -uall
git check-ignore -v "$A" || echo "A: NOT ignored"
git check-ignore -v "$B" || echo "B: NOT ignored"
```

Real output:

```
?? scripts/check.sh.h4M481
A: NOT ignored
.gitignore:1:*.tmp.*	scripts/check.sh.tmp.4JRBcB
```

The short-suffix file is untracked (dirty worktree, next run refuses). The
`.tmp.` file is invisible to git — and `find scripts -maxdepth 1 -name
'check.sh.tmp.*'` finds it, so the harness can assert on it.

## What worked

Make the temp name carry the token the ignore rule and the litter probe already
key on — the suffix encodes *why* the file may be orphaned, which is the whole
point of a crash-safety temp:

```bash
TMP_DST="$(mktemp "$DST.tmp.XXXXXX")" \
  || { echo "ERROR: cannot create temp file next to $DST" >&2; exit 1; }
# ... write, fsync-close, then:
mv -f "$TMP_DST" "$DST"
```

Now a hard kill leaves `scripts/check.sh.tmp.4JRBcB`: gitignored, so the
worktree stays clean and the next run proceeds; still matched by the harness's
`-name "*.tmp.*"` litter assertion, so the test proves the leftover is
*ignored but detectable* rather than invisible. Also worth adding to the harness:
assert the leftover is ignored (`git check-ignore -q`), not merely absent.

## Takeaway

A temp-file name is part of your ignore contract — if the pattern says
`*.tmp.*`, `mktemp` has to be told `.tmp.`; otherwise the leftover from the crash
you were defending against is the thing that stops the recovery run.
