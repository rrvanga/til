# `cp -p` carries the *source* mode — a reconciler that copies backward silently strips the exec bit

**Date:** 2026-11-21
**Tags:** `bash`, `permissions`, `ops-drift`

## The problem

An ops-drift reconciler syncs a script between a repo worktree and its deployed copy under `~/.hermes/scripts`, in either direction (`--toward=repo` / `--toward=deployed`). The apply path was:

```bash
cp -p "$SRC" "$DST.tmp.$$" && mv -f "$DST.tmp.$$" "$DST"
```

The intent of `-p` was "keep permissions intact". It does the opposite of what a reconciler needs: if the *source* has drifted on permissions (a deployed copy that lost `+x` after a restore, an rsync without `-p`, an editor that rewrites in place), the copy stamps that wrong mode onto the destination — including the repo file, turning a versionable `0755` script into `0644`. Nothing warns; the content is now identical and the next CI run dies on `Permission denied`.

## What I tried

Reproduced it in a scratch dir with a repo file at `0755` and a deployed copy at `0644`, reconciling deploy → repo:

```bash
D=~/scratch/moderef-demo
mkdir -p "$D/repo" "$D/deploy"
printf 'echo hi\n' > "$D/repo/check.sh"; printf 'echo hi\n' > "$D/deploy/check.sh"
chmod 755 "$D/repo/check.sh"; chmod 644 "$D/deploy/check.sh"
stat -c '%a %n' "$D/repo/check.sh" "$D/deploy/check.sh"
cp -p "$D/deploy/check.sh" "$D/repo/check.sh"
stat -c '%a %n' "$D/repo/check.sh"
```

The repo file comes out `644`. Confirmed this is `-p` doing exactly what it says — preserve the source's attributes — not a bug in `cp`. The same trap exists with `install -m`, `rsync -a`, `tar -xp`, and `mv` across filesystems.

Two dead ends worth naming:

- `cp -p` *and then* `chmod $(stat -c %a "$DST")` — works, but resolves the destination mode *after* the copy overwrites logic, so it silently no-ops when `$DST` didn't exist yet. You also lose the error signal: a failed `chmod` is invisible behind the `mv`.
- `install -m "$(stat -c %a "$DST")"` — same ordering problem, plus `install` can't create the tmp name atomically without extra flags.

## What worked

Copy content without `-p`, apply the *destination's* mode to the temp file before the atomic rename, and refuse the copy outright if the mode can't be applied:

```bash
TMP_DST="$DST.tmp.$$"
cp "$SRC" "$TMP_DST" || { rm -f "$TMP_DST"; echo "ERROR: copy $SRC -> $DST failed" >&2; exit 1; }
if [ -e "$DST" ] && ! chmod --reference="$DST" "$TMP_DST"; then
  rm -f "$TMP_DST"
  echo "ERROR: cannot preserve mode of $DST; refusing copy of $SRC" >&2
  exit 1
fi
mv -f "$TMP_DST" "$DST"
```

Real output, same scratch setup:

```
--- before ---
755 .../repo/check.sh
644 .../deploy/check.sh
--- after cp -p (deploy -> repo) ---
644 .../repo/check.sh
--- after chmod --reference + mv ---
755 .../repo/check.sh
--- cp -p creating a NEW file ---
644 .../new-copy.sh
```

The `[ -e "$DST" ]` guard is the part that matters: `chmod --reference` on a non-existent destination fails, so a *new* file legitimately inherits the source mode (last line, `644` — correct, there is no destination mode to preserve). An existing file keeps its live mode. `mv -f` is a rename within the same directory, so the inode and its `0755` survive untouched.

## Takeaway

`-p` means "preserve the source's attributes", never "preserve the destination's" — when reconciling an existing file, copy bare, `chmod --reference="$DST"` the temp, then rename.
