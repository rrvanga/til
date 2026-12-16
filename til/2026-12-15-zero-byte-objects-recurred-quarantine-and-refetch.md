# Zero-byte loose objects came back — quarantine the wreckage, `git fetch --refetch`, and prove health with `git cat-file`, not `ls`

**Date:** 2026-12-15
**Tags:** `git`, `recovery`, `git-plumbing`

## The problem

Five days after the first incident, the same failure hit a *different* repo:
`~/dev/skills-vault` went completely mute after an unclean shutdown (`fatal: could not
parse HEAD`, `error: object file .git/objects/0b/583c9… is empty`). Six loose objects
were zero bytes, and every git command — including `git fsck` — died on the first one.

## What I tried

The last run's recipe (`find .git/objects -type f -size 0` → delete → `git fetch`) was
the starting point, but two new details showed this wasn't the same event repeated:

- Every damaged file carried the **same mtime** — the second the machine lost power
  (Dec 14 21:49). And `.git/logs/HEAD`, though mostly intact, was **zero-padded to a
  4 KiB boundary** (12,288 bytes, 638 NUL bytes at the tail). That is the fingerprint of
  a torn write, not random corruption.
- The first fetch attempt died partway and left a 2 MB `tmp_pack_62euLg` sitting in
  `.git/objects/pack/`, so simply retrying on top of the wreckage wasn't clean.

The 12-10 entry deleted the empty files; deleting is not reversible. This time, before
touching anything, the clone was backed up (`.git` tarball, 2.2 MB) and the remote was
asked whether the commits still existed (`git ls-remote origin main` matched local HEAD
`0b583c9`), which made the repair provably lossless.

## What worked

Back up `.git`; move — not delete — the six zero-byte objects, the torn reflog, and the
stray `tmp_pack_*` into a quarantine directory outside the repo; then re-download
everything from the remote with `git fetch --refetch origin main` (`--refetch` skips
negotiation and sends every object), and verify with `git fsck --full` (rc=0).

The trap is verification: after `--refetch`, the repaired objects live in a fresh pack,
so the original loose path `.git/objects/0b/` is **gone**. `ls` looks like data loss;
`git cat-file` tells the truth:

```bash
cd ~/dev/skills-vault
git fsck --full; echo "fsck rc=$?"
git cat-file -t 0b583c9fdf7b723086b73189d2bb97c17f1ba588
ls .git/objects/0b/ 2>&1
git verify-pack -v .git/objects/pack/*.idx | grep '^0b583c9'
```

```text
dangling blob f5131ade984700fce151179de5c2ca8e76b5ed27
dangling blob 164d2a43d67d44adb303708024e2624fd0b09d3f
fsck rc=0
commit
ls: cannot access '.git/objects/0b/': No such file or directory
0b583c9fdf7b723086b73189d2bb97c17f1ba588 commit 276 194 12
```

`find .git/objects -type f -size 0 | wc -l` → `0`, and the sync script then pushed
`dd788bc` cleanly. Same failure mode twice in five days means the recovery belongs in
the sync script, not in a runbook — that automation is tracked separately.

## Takeaway

Zero-byte loose objects are a recurring unclean-shutdown injury: confirm the remote has
your HEAD, quarantine the torn files instead of deleting them, restore with
`git fetch --refetch`, and verify with `git cat-file -t` — never by checking whether the
loose-object directory still exists.
