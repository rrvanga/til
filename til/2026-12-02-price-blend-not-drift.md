# A 1.2083× rate "mismatch" was a peak/off-peak blend, not stale pricing

**Date:** 2026-12-02
**Tags:** `pricing`, `verification`, `meters`

## The problem

Auditing the Go meter's `GO_RATES` table against the provider's live model
catalog, two DeepSeek rows came back 1.2083× above the endpoint's quoted price
on every field — input, output, and cache-read. That is exactly the kind of
uniform ratio you expect from a stale or doubled price, so it looked like a
real bug heading into a PR review.

## What I tried

First the numbers, from the public catalog endpoint (`/inference/go/v1/models`,
USD per 1M tokens):

```bash
curl -sS https://opencode.ai/inference/go/v1/models -o go_models.json
python3 parse_models.py < go_models.json   # prints id + cost object for chosen ids
```

```text
deepseek-v4.1-flash {"multipliers": [{"factor": 2, "when": {"any": [{"all": [{"utc_hours": {"gte": "01:00"}}, {"utc_hours": {"lt": "04:00"}}]}, {"all": [{"utc_hours": {"gte": "06:00"}}, {"utc_hours": {"lt": "10:00"}}]}], "utc_days": {"in": ["mon","tue","wed","thu","fri"]}}}], "text": {"input": {"cache": {"read": 0.003}, "price": 0.15}, "output": {"price": 0.6}}}
gemini-4-argon {"text": {"input": {"cache": {"read": 0.2}, "price": 4}, "output": {"price": 20}}}
```

The meter says `deepseek-v4.1-flash: (0.18125, 0.725, 0.003625)`. Base price is
`(0.15, 0.60, 0.003)`. Ratio: 1.208333 — the "mismatch". But the endpoint also
ships a `multipliers` block: factor 2 during 01:00–04:00 and 06:00–10:00 UTC,
Mon–Fri. `DS_PEAK_TIERS` in the same file already lists both tiers exactly:
`(0.15, 0.60, 0.003)` off-peak and `(0.30, 1.20, 0.006)` peak.

So the meter row is a **time-weighted blend**, not a stale price:

```bash
awk 'BEGIN{printf "blend=%.5f ratio=%.6f\n", 0.15*0.792+0.30*0.208, 0.18125/0.15}'
```

```text
blend=0.18120 ratio=1.208333
```

0.792 off-peak + 0.208 peak reproduces the stored value to within rounding.

## What worked

Check the multiplier block **before** touching a rate row, and compare the
meter against the *base* price, not against its own blended average:

```bash
# 1. does the SKU have conditional pricing at all?
python3 parse_models.py < go_models.json | grep -c multipliers
# 2. does the meter already store both tiers?
grep -n "DS_PEAK_TIERS" -A8 ~/.hermes/scripts/token_usage_report.py
# 3. guard that the two meter copies stay identical (not that they're correct)
cd ~/dev/agent-lab && python3 scripts/check-go-rates-parity.py
```

```text
PARITY OK: 77 rate rows identical in both meters
```

Two "fixes" were one keystroke away and both wrong: resetting the rows to base
price under-counts ~17%, resetting to peak price over-counts ~65%. For a meter
that bills the whole week, the blend is the honest number.

## Takeaway

A uniform price ratio is a hint, not a verdict — if the provider's catalog ships
`multipliers`, diff against the base price and confirm the meter stores every
tier before "correcting" anything; parity checks prove copies agree, never that
either one is right.
