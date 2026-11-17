# `cp` writes *through* a symlink; `cp` to a temp name then `mv -f` replaces the link — and `[ -d ]` is true for both cases

**Date:** 2026-11-16
**Tags:** `bash`, `cp`, `symlinks`, `ops-drift`

## The problem

Reconcile code in `check-ops-drift.sh --tidy --apply` copies one script over another — repo side to the deployed `~/.hermes/scripts` side, or the reverse. I added a `[ -L "$DST" ]` refusal in front of every write so a reconcile can never mutate a file *outside* the two directories it owns. The obvious follow-up question came up in review: is that guard actually load-bearing, or is it theatre?

Answering it properly meant finding out what `cp`, and the write pattern the script actually uses, do to a symlink at the destination. The docs are vague; the behaviour is not, and it differs between the two patterns.

## What I tried

A throwaway directory pair — `repo/` and `hermes/` — with a symlink pretending to be a decompressed repo file:

```bash
echo 'ORIGINAL-HERMES-COPY' > "$D/hermes/backup.sh"
ln -s "$D/hermes/backup.sh" "$D/repo/backup.sh"
echo 'REPO-VERSION' > "$D/repo/backup.sh.src"
```

**Case A — plain `cp` onto the symlink.** This is what a naive reconcile does, and what most people assume "copy over the file" means:

```
$ cp -p "$D/repo/backup.sh.src" "$D/repo/backup.sh"; echo "cp rc=$?"
cp rc=0
hermes target now: REPO-VERSION
repo path still a symlink? yes
```

`cp` followed the link and overwrote the **target** — the live deployed copy — while leaving the link in place. Exit status 0, no warning, and the drift scan afterwards still sees a symlink where it expected a regular file. A "sync from repo" run silently mutated the thing it was supposed to be syncing *from*.

**Case B — the pattern the script actually uses** (`cp` to `$DST.tmp.$$`, then `mv -f`): same setup, different result:

```
$ cp -p "$D/repo/backup.sh.src" "$D/repo/backup.sh.tmp.999"
$ mv -f "$D/repo/backup.sh.tmp.999" "$D/repo/backup.sh"; echo "mv rc=$?"
mv rc=0
hermes target now: ORIGINAL-HERMES-COPY
repo path still a symlink? no
repo path content: REPO-VERSION
```

`mv` uses `rename(2)`, which replaces the *directory entry* — the symlink is gone, the file it pointed at is untouched. So the `-L` guard is not what saves the deployed copy here; the temp-file-and-rename discipline is. But `mv` does not rescue every shape.

**Case C — the test ordering trap.** `[ -L ]` and `[ -d ]` are not mutually exclusive:

```
$ [ -L "$D/repo/dircase" ] && echo "-L: true"
-L: true
$ [ -d "$D/repo/dircase" ] && echo "-d: true  (follows the link)"
-d: true  (follows the link)
```

A symlink pointing at a directory satisfies both. If the `-L` branch is written *after* the `-d` branch (or folded into an `elif` chain in the wrong order), a link-to-directory is classified as "directory" and the symlink check never fires.

**Case D — `mv` onto a link-to-directory** moves *into* it:

```
$ mv -f "$D/repo/dircase.tmp.999" "$D/repo/dircase"; echo "mv rc=$?"
mv rc=0
dst still symlink? yes
landed inside target dir: dircase.tmp.999
```

No error, no replacement — the temp file is now litter inside a directory outside the reconcile's control, the destination is still a symlink, and the drift is unchanged. This is the case where the guard earns its keep even with temp+rename: without it the script prints `APPLIED:`, then rescans, still sees the drift, and exits non-zero — a "success" that produced nothing but pollution.

## What worked

Check the link case **first**, refuse loudly, and put the human-readable reason on stderr while keeping stdout a parseable contract:

```bash
DST="$D/hermes/second.sh"   # symlink created beforehand
if [ -L "$DST" ]; then
  echo "ERROR: refusing to write through symlink $DST" >&2
  printf 'REFUSED: validation — see stderr\n'
  exit 1
elif [ -d "$DST" ]; then
  echo "ERROR: refusing to overwrite existing directory $DST" >&2
  printf 'REFUSED: validation — see stderr\n'
  exit 1
fi
```

```
$ # with the -L branch first
REFUSED: refusing to write through symlink /home/…/symdemo.320c53/repo/second.sh
```

That is the guard now in `scripts/check-ops-drift.sh` (commit `6acf72b`), covered by two harness cases: a dry-run refusal (link target verified byte-identical afterwards) and a directory-at-destination case in both modes (`exit 1`, no `APPLIED:`, no `*.tmp.*` litter).

The honest label on it: **defence-in-depth, not the current safety mechanism.** The deployed copy is safe today because writes go to `$DST.tmp.$$` and land via `mv -f`; the `-L` refusal exists so a future refactor to plain `cp "$SRC" "$DST"` — which looks like a simplification — cannot quietly turn a repo-to-deploy sync into a write into the live directory. The `-d` refusal, by contrast, is load-bearing right now: it's the only thing preventing the half-success in case D.

A side-observation from the same session, worth remembering before treating `cmp` as a boolean: `cmp -s` returns **2** when it cannot compare (missing operand) and **1** when the contents differ. `if ! cmp -s …` conflates "differs" with "couldn't look".

## Takeaway

Write deploys as `cp` to a temp name plus `mv -f` onto the target — that is what makes rename replace the symlink instead of writing through it — and test `[ -L ]` before `[ -d ]`, because a symlink to a directory passes both and `mv` will happily drop your file inside it.
