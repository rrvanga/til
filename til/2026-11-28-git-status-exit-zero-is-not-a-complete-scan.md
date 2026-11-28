# `git status` exits 0 with a warning on stderr — a path it could not read just disappears from the porcelain

**Date:** 2026-11-28
**Tags:** `git`, `bash`, `fail-closed`, `ops-drift`

## The problem

A reconciler script keeps `~/.hermes/scripts` in sync with the copy in a git repo. Before writing, it guards with `git status --porcelain` and refuses when the worktree is dirty. The guard trusted the exit code: `rc=0` plus empty output meant "clean".

A review of that guard found the hole: `git status` reports *scan* problems as **warnings on stderr while still exiting 0**. It does not escalate to a non-zero status when it merely fails to open a directory. So a tree that git could only partly read produced a short — or empty — porcelain listing and `rc=0`, and the reconciler would have copied over an uncommitted edit it never saw.

## What I tried

First reproduction: one modified *top-level* tracked file plus one `chmod 000 sub` directory. That did **not** blank the output — git still listed ` M tracked.txt`. So the failure isn't "empty porcelain"; it's per-path. What vanished was everything under the unreadable directory.

Second reproduction, aimed at that: a modified tracked file **inside** the unreadable directory. That is the real silent loss.

```bash
# modified tracked file at sub/inner.txt, then:
chmod 000 sub
git status --porcelain          # rc=0, and no line for sub/inner.txt at all
# stderr: sub/inner.txt: Permission denied
#         warning: could not open directory 'sub/': Permission denied

chmod 755 sub
git status --porcelain          #  M sub/inner.txt
```

Same index, same working tree, two different answers, both `rc=0`. `git diff --quiet` does catch this case (`rc=1`), but `status` alone is what the guard was reading.

## What worked

Treat stderr as part of the status result, not as cosmetic noise — any byte on stderr means the scan is incomplete, so refuse:

```bash
err=$(git status --porcelain 2>&1 >/dev/null) || { echo "REFUSED: status rc=$?" >&2; exit 1; }
[ -z "$err" ] || { echo "REFUSED: status-incomplete — $err" >&2; exit 1; }
git status --porcelain
```

Real output on the probe repo (git 2.56.1):

```text
$ chmod 000 sub
$ git status --porcelain
sub/inner.txt: Permission denied
warning: could not open directory 'sub/': Permission denied
rc=0
$ chmod 755 sub && git status --porcelain
 M sub/inner.txt
rc=0

$ err=$(git status --porcelain 2>&1 >/dev/null); rc=$?
rc=0 stderr=sub/inner.txt: Permission denied
warning: could not open directory 'sub/': Permission denied
```

The guard exits 1 above instead of returning an empty clean listing. `--force` can downgrade it to a loud `WARN`, but the default path must refuse. Negative tests for this are cheap with a `chmod` in a throwaway repo — no shims needed.

## Takeaway

An exit code from `git status` answers "did git run", not "did git see everything" — if stderr is non-empty, the porcelain is a partial view and any tool that overwrites based on it is fail-open.
