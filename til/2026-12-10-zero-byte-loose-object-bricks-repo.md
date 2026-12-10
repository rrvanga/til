# A zero-byte loose object bricks every git command — clear it, then `git fetch` restores it

**Date:** 2026-12-10
**Tags:** `git`, `recovery`, `fail-closed`

## The problem

A data-refresh repo (`llmcost`) stopped answering to *any* git command — `git status`,
`git log`, `git fsck`, all of them — with:

```text
error: object file .git/objects/f8/0442df2382c119d0a1ed2799b461ae5e5904c1 is empty
fatal: loose object f80442df2382c119d0a1ed2799b461ae5e5904c1 (stored in .git/objects/f8/0442df2382c119d0a1ed2799b461ae5e5904c1) is corrupt
```

The whole repo was unusable, and the usual first responder — `git fsck` — dies on the
same object before it can tell you anything else.

## What I tried

`git fsck --connectivity-only` was no help: it aborts on the identical object instead of
completing a scan, so it reports the *symptom* and none of the *extent*.

Assuming there was exactly one bad object was the wrong instinct. The commit named in
the error is just the first one git happens to hash. Counting the real damage needs a
filesystem check, not a git command:

```bash
find .git/objects -type f -size 0
```

```text
.git/objects/4f/8bb4ef981ee6a50d047f534c4221ec33635eba
.git/objects/1e/a36ad1609fdaab26b69e22de7a7d4e69e570c2
.git/objects/f4/e82dcbd0a589a5ef4d1e50c9e3ff9c776f2779
.git/objects/f8/0442df2382c119d0a1ed2799b461ae5e5904c1
```

Four empty files among 19 loose objects. `f8/0442…` is `HEAD`. Fixing only the object
from the error message would have surfaced the next one, and the next.

## What worked

Test on a copy, then: delete the empty objects, confirm git can now speak plainly, and
let `git fetch` re-download whatever the remote still has. Removing the files converts
"is corrupt" (git refuses to even start) into "invalid sha1 pointer" (git tells you
exactly what is missing) — that honesty is the point of the step, not the fix itself.

```bash
cd ~/llmcost
find .git/objects -type f -size 0          # 4 of 19 loose objects, HEAD's commit among them
git fsck --connectivity-only               # now: refs/heads/main: invalid sha1 pointer f80442d…
git fetch origin                           # objects are reachable from origin/main → restored, rc=0
git log --oneline -3
```

```text
f80442d data: update model pricing (2026-12-04)
1d8c168 data: update model pricing (2026-12-02)
845a0a8 data: update model pricing (2026-12-01)
```

The working tree was never touched and the commit hashes came back identical. This only
works when the lost objects were pushed — a local-only commit has no remote to restore it
from, and then the fallback is a bundle or another clone. Test on a copy either way;
deleting objects is not a step to improvise on the only copy.

## Takeaway

When git says "loose object is corrupt", stop asking git: `find .git/objects -type f -size 0`
gives you the full list of damage, and empty objects the remote still has are repaired by
`git fetch` — but check the blast radius on a copy first.
