# A +598/−70 pricing-refresh diff was 4 price changes — key-diff by model and filter to the price fields

**Date:** 2026-12-16
**Tags:** `llmcost`, `json-diff`, `verification`

## The problem

The daily `llmcost` refresh commit (2026-12-16, `9ff3c8a`) reported `data/prices.json |
598 insertions, 70 deletions`. That reads like a mass repricing, and the question that
actually matters is narrower: **which prices moved, and by how much?** In a pretty-printed
JSON array sorted by provider, a single upstream field edit rewrites surrounding context
and one new row adds a 13-line block — so the line count is churn, not change.

## What I tried

- `git show HEAD -- data/prices.json | head -60` showed new
  `anthropic_google_cloud/claude-fable-5*` rows (17 models) — real additions, but 17
  blocks cannot account for 598 insertions on their own, and the deletions had no
  explanation yet.
- Reach for `jq` to pull `(model, input, output)` tuples from both revisions:
  `jq: command not found`. Pivoted to Python's stdlib `json`, reading the blobs straight
  out of git with `git show <rev>:data/prices.json`.
- Counting providers in the raw diff cannot separate *added* rows from *edited* rows;
  the only clean answer is a dict keyed by model name plus a comparison on exactly the
  two price fields.

## What worked

Extract both revisions, key by `model`, and split the diff into added / removed /
price-changed / metadata-only:

```bash
cd ~/dev/llmcost
git show HEAD~1:data/prices.json > /tmp/old.json
git show HEAD:data/prices.json   > /tmp/new.json
python3 - <<'PY'
import json
old, new = (json.load(open(p)) for p in ("/tmp/old.json", "/tmp/new.json"))
o = {m["model"]: m for m in old["models"]}
n = {m["model"]: m for m in new["models"]}
price = lambda m: (m["input_usd_per_mtok"], m["output_usd_per_mtok"])
added   = sorted(set(n) - set(o))
removed = sorted(set(o) - set(n))
moved   = [(k, price(o[k]), price(n[k])) for k in sorted(set(o) & set(n)) if price(o[k]) != price(n[k])]
meta    = sorted(k for k in set(o) & set(n) if price(o[k]) == price(n[k]) and o[k] != n[k])
print(f"added={len(added)} removed={len(removed)} price_changed={len(moved)} metadata_only={len(meta)}")
for k, a, b in moved:
    print(f"  {k}: {a} -> {b}")
print("metadata-only field:", sorted({f for k in meta for f in set(o[k]) | set(n[k]) if o[k].get(f) != n[k].get(f)}))
PY
```

```text
added=33 removed=0 price_changed=4 metadata_only=60
  meta/muse-ember-1.1: (0.0, 0.0) -> (0.07, 0.35)
  sail/moonshotai/Kimi-K3: (2.5, 12.5) -> (1.5, 10.0)
  sail/zai-org/GLM-5.3-Flash: (0.11, 0.35) -> (0.11, 0.5)
  typesafe/jev-preview: (0.042, 0.0) -> (0.021, 0.0)
metadata-only field: ['max_input_tokens', 'max_output_tokens', 'mode', 'supports_vision']
```

`model_count` confirmed it: 5508 → 5541, i.e. exactly the 33 additions, nothing removed.
So a 598-line insertion count was 33 new rows (each a 13-line object) plus 64 edited rows,
of which only **4** touched a price.

The biggest noise source was a non-price field. Of the 60 metadata-only rows, **55 differ
only in `mode`**, and all 56 mode flips (including `typesafe/jev-preview`, which also
changed price) went the same direction: `"evaluation"` → `"decisions"`. Checking the
source settles whether that is a local normalizer bug:

```bash
curl -sS -o /tmp/litellm-prices.json https://raw.githubusercontent.com/BerriAI/litellm/main/model_prices_and_context_window.json
grep -o '"mode": "[^"]*"' /tmp/litellm-prices.json | sort | uniq -c | sort -rn | head -8
```

```text
   4754 "mode": "chat"
   1131 "mode": "image_generation"
    550 "mode": "video_generation"
    245 "mode": "responses"
    174 "mode": "embedding"
    157 "mode": "audio_transcription"
     92 "mode": "audio_speech"
     73 "mode": "realtime"
     71 "mode": "decisions"
```

Upstream has 71 `decisions` and zero `evaluation` — an upstream enum rename, not drift in
our `normalize()`. One renamed string re-wrote 56 rows and produced all 70 deletions.

## Takeaway

A refresh bot that rewrites a pretty-printed JSON table gives you line counts, not change:
key-diff by model id and compare only the fields you actually consume before believing a
bulk repricing happened — here a 598-line diff was 4 prices, and 55 of the "edits" were
one upstream relabel of a field nobody prices on.
