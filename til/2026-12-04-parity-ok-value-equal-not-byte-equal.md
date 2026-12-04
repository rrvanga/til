# PARITY OK on two GO_RATES blocks that differ on 28 lines — the values agreed, the bytes didn't

**Date:** 2026-12-04
**Tags:** `python`, `verification`, `ops-drift`, `pricing`

## The problem

Two meter scripts each carry their own copy of the same `GO_RATES` price
table, and a guard compares them so a rate fix can't land in one file and
miss the other. The guard parsed both blocks with `ast.literal_eval` and
compared the resulting dicts — so it printed `PARITY OK` while the *text* of
the two blocks had drifted apart (padding before the trailing comments).

That is a real gap, not cosmetics: the tables are 78 rows of hand-maintained
data, and the only cheap way to confirm that the copy which actually runs
matches the repo is a byte comparison (`cmp`/`diff`) — importing those
scripts to compare semantics is not an option, they do work at import time.
A value-equal, byte-different pair reads as "identical" to the guard and as
"28 lines changed" to `diff`.

## What I tried

The drift showed up as a commit that exists *only* to make the blocks
`diff` empty — 14 insertions, 14 deletions, no value change:

```bash
cd ~/dev/agent-lab
git diff --stat 06f971c 5141eed -- scripts/     # 14 insertions(+), 14 deletions(-)
git diff -w --stat 06f971c 5141eed -- scripts/  # prints nothing: -w ignores it
```

`git diff -w` returning empty is the tell: whitespace-blind tooling cannot see
this class of change at all, so "review the diff" and "compare the values" both
pass on a pair that no longer matches byte for byte.

To prove the guard itself was the weak link, I ran the old and the new checker
against the *same* historical blobs, in a scratch tree (the checker resolves
its paths from its own location, so copying it next to the blobs is enough):

```bash
D=$(mktemp -d)/scripts; mkdir -p "$D"
git show 06f971c:scripts/morning_context.py        > "$D/morning_context.py"
git show 06f971c:scripts/token_usage_report.py     > "$D/token_usage_report.py"
git show 06f971c:scripts/check-go-rates-parity.py  > "$D/check-old.py"
cp scripts/check-go-rates-parity.py                  "$D/check-new.py"
python3 "$D/check-old.py"; echo "rc=$?"
python3 "$D/check-new.py"; echo "rc=$?"
```

```text
PARITY OK: 77 rate rows identical in both meters
rc=0
BLOCK TEXT DIFFERS: morning_context.py and token_usage_report.py GO_RATES blocks are not byte-identical
--- morning_context.py
+++ token_usage_report.py
@@ -51,23 +51,23 @@
-    'cat-jam-free':     (0.0, 0.0, 0.0, 0.0),   # free Zen model (new 10-13, paid39/zen85); ...
+    'cat-jam-free':     (0.0, 0.0, 0.0, 0.0),         # free Zen model (new 10-13, paid39/zen85); ...
rc=1
```

Same input, opposite verdicts. The rows were never in dispute — only the
whitespace was.

## What worked

Keep the value check (it tells you *which model* disagrees) and add a byte
check on the raw block text with a unified diff, returning the same failure
code:

```python
block_a, block_b = (read_block(p) for p in FILES)
if block_a != block_b:
    print(f"BLOCK TEXT DIFFERS: {FILES[0].name} and {FILES[1].name} "
          "GO_RATES blocks are not byte-identical")
    print("\n".join(difflib.unified_diff(
        block_a.splitlines(), block_b.splitlines(), lineterm="")))
    return 1
```

```text
$ python3 scripts/check-go-rates-parity.py
PARITY OK: 78 rate rows identical in both meters
GO_RATES blocks byte-identical
rc=0
```

The reference value check now passes by construction: a padding-only edit to
one file is a failure, not a green light, and the failure names the exact line.

## Takeaway

A parity check is only as strong as the comparison you coded into it — if what
ships is a byte copy, assert byte equality on the raw block and print the
diff; value equality plus `git diff -w` will call a 28-line text change
invisible.
