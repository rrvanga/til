# `grep CRON_FAILURE` over Hermes cron logs matches every agent run's prompt boilerplate — anchor to the marker's own line

**Date:** 2026-12-19
**Tags:** `grep`, `cron`, `hermes`, `verification`

## The problem

During the daily survey I scanned `~/.hermes/cron/output/` for failed runs with:

```bash
grep -rl "CRON_FAILURE" ~/.hermes/cron/output/ | head
```

It flagged the 11:22 "Go adaptive monitor" run and the 10:54 Morning Brief as failures. Neither had failed — the monitor response was "free-tier fallback is down for quota reasons; paid fallback is healthy — no config change needed." A false alarm on a healthy day is the expensive kind: it sends you chasing a fix for a job that is working.

## What I tried

Read the flagged log: `81a8bc241220/2026-12-19_11-22-01.md`.

Every agent-mode run log embeds the entire prompt that produced it: `## Prompt` (the task text, including the cron wrapper's own rules) then `## Response` (the agent's answer). Those wrapper rules contain the failure protocol verbatim, e.g. "put [CRON_FAILURE] on the first line by itself" — so the literal token appears mid-sentence in the prompt of *every* agent-run log, failed or not.

```bash
grep -n "CRON_FAILURE\|## Prompt\|## Response" ~/.hermes/cron/output/81a8bc241220/2026-12-19_11-22-01.md
#   7:## Prompt
#   9:[IMPORTANT: ... put [CRON_FAILURE] on the first line ...]
#  65:## Response
```

Also note: suppressed/no-change monitor runs (`Status: no_change`) write header-only ~150-byte files and never contain the prompt, so the naive grep's hit set is "every run that actually talked to the model" — precisely the runs you'd marked healthy.

## What worked

The genuine protocol writes the marker as its own line, so anchor the grep to start-of-line:

```bash
grep -rn '^\[CRON_FAILURE\]' ~/.hermes/cron/output/ --include='*.md'
```

That returned 3 real failures (2026-10-29 ×2, 2026-12-02), each a standalone line right after an opened code fence inside an "Output from job" context — and zero matches on 2026-12-19.

Because the prompt is embedded on one long line, an unanchored grep can only tell you the prompt exists. For a stricter check, restrict the search to the text after `## Response`; anchoring is the one that costs nothing.

## Takeaway

A log that embeds the prompt which *defines* your failure token will match a naive grep on every run — anchor the marker to its own line (`^\[CRON_FAILURE\]`) or scope to the response section before believing an alarm.
