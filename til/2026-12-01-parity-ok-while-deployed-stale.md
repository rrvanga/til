# A repo-internal parity check says PARITY OK while the copy cron actually runs bills at the wrong rate

**Date:** 2026-12-01
**Tags:** `ops-drift`, `bash`, `verification`

## The problem

A model's launch discount expired at midnight, so the price table had to go back to
list price. The table exists twice: `scripts/morning_context.py` in the git repo, and
`~/.hermes/scripts/morning_context.py` which the 07:30 cron job runs — the job is
registered as `"script": "morning_context.py"`, a bare name, so it resolves inside the
deployed directory. The repo copy is documentation; it is never executed.

Two guards were supposed to catch a price change. They disagreed, and the one that
failed returned a WARN with exit 3, which nothing was watching:

```
$ python3 scripts/check-go-rates-parity.py
PARITY OK: 77 rate rows identical in both meters          # exit 0

$ bash scripts/check-ops-drift.sh --quiet
WARN: morning_context.py content differs (one side edited; reconcile via repo then re-deploy)
WARN: token_usage_report.py content differs (one side edited; reconcile via repo then re-deploy)
                                                          # exit 3
```

Green on one, red on the other, same two files. The parity script's `FILES` list is
built from `ROOT / "scripts"` for *both* entries, so it can only ever compare the repo
against itself — it is structurally blind to the deployed copy. A checker whose
contract is "these two files agree" stays green when both of them are stale together.

## What I tried

The usual assumption is that the deployed file is the stale one and the repo is truth,
so the obvious move is "just deploy from the repo". Before doing that I grepped for the
row I meant to edit, at the merge base:

```
$ git show 1b7f137:scripts/morning_context.py | grep -c "'gemini-4-argon':"
0
```

The row did not exist in git at all. The fix had no line to fix — the deployed table was
*ahead* of the repo, not behind it, and a repo → deployed reconcile would have deleted
whatever the repo lacked.

## What worked

Ask which side is a superset *before* letting a reconciler pick a direction. Extract the
table block from each side, reduce to a sorted key set, and `comm` the two:

```bash
T=$(mktemp -d)
ext() { awk '/^GO_RATES *= *\{/{f=1;next} f&&/^\}/{f=0} f' "$1"; }
git show 1b7f137:scripts/morning_context.py > "$T/repo.py"

ext "$T/repo.py" | grep -oP "^ +'[a-z0-9.-]+':" | tr -d " ':" | sort -u > "$T/repo.keys"
ext "$HOME/.hermes/scripts/morning_context.py" | grep -oP "^ +'[a-z0-9.-]+':" | tr -d " ':" | sort -u > "$T/live.keys"

echo "repo-base rows: $(wc -l < "$T/repo.keys")  deployed rows: $(wc -l < "$T/live.keys")"
echo "only-in-deployed: $(comm -13 "$T/repo.keys" "$T/live.keys" | wc -l)   only-in-repo: $(comm -23 "$T/repo.keys" "$T/live.keys" | wc -l)"
```

Real output:

```
repo-base rows: 57  deployed rows: 77
only-in-deployed: 20   only-in-repo: 0
```

Zero on the right is the licence to copy backward: nothing in the repo is absent from
deployed, so `repo ← deployed` cannot lose a rate row, and only then is it safe to edit
the value in the repo and push it forward. (The expired-promo row was sitting in that
20-row gap, i.e. the price that needed changing only existed in the file git doesn't own.)

So the order is: direction test → sync the lagging side → change the value in the repo →
deploy repo → deployed → re-run *both* guards, because neither one alone covers this.

## Takeaway

A parity check that reads only the repo is green by construction when both repo copies
drift behind the deployed one — and before you let a reconciler point at a side, count
the keys each side has that the other lacks; `0` one way means lossless, anything else
means you are about to delete rows.
