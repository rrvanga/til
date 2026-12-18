# `(d.get('issues') if isinstance(d, dict) else d) or []` turns a scanner's error payload into a silent "clean" scan

**Date:** 2026-12-18
**Tags:** `python`, `fail-closed`, `cron`

## The problem

`skillspector_watch.sh` is a Monday-morning cron watchdog: run `skillspector scan`,
filter the JSON to *new* findings vs a baseline, print nothing when clean, and let the
exit code be the alarm. Its filter opened the scan output like this:

```python
d = json.load(open(sys.argv[1]))
issues = (d.get('issues') if isinstance(d, dict) else d) or []
```

That line was written to be forgiving — accept either `{"issues": [...]}` or a bare
list. What it actually does is collapse *every* unexpected payload into "zero issues",
which is the same value a genuinely clean scan produces. A scanner that failed and
wrote `{"error": "...", "code": 2}` exits the filter at `sys.exit(0)` with no output,
so the watchdog reports a clean week.

## What I tried

First checked whether the error even reaches the filter. The scan rc was never captured
at all — only the filter's rc was propagated (that part had been fixed earlier, when a
trailing `rm -f` owned the status). So a scanner that exits 2 without crashing the
parser also produced 0.

Then reproduced the shape bug for real. Stub `skillspector` that writes an error-shaped
payload and exits 2, same fake `HOME` for both versions of the script:

```bash
# stub: printf '{"error": "baseline is not a file: /home/u/....json", "code": 2}' > "$out"; exit 2
$ HOME=/tmp/til18run/home bash old.sh; echo "rc=$?"   # main: pre-fix
rc=0
$ HOME=/tmp/til18run/home bash new.sh; echo "rc=$?"   # PR #48
skillspector_watch: unexpected scan JSON shape (expected object with list 'issues')
rc=2
```

The dead end worth recording is the type table my first guess missed — I expected a
crash, not a pass. There is no crash because the comprehension guards each item with
`isinstance(issue, dict)`:

```text
error payload        old_issues=[]    kept=0  -> silent clean
issues is a string   old_issues='PE2' kept=0  -> silent clean   (iterates chars, all non-dict)
bare list            old_issues=[{...}] kept=1 -> reported
```

`isinstance` on the *element* looks like defensive coding and instead launders a
wrong-typed `issues` into an empty result.

## What worked

Validate the shape before touching it, and fail with a distinct nonzero code instead
of coercing. `filter_rc` is 2 ("cannot trust the output"), the scanner's own code is
propagated too, and both are combined with `max` so neither can mask the other:

```bash
env -u PYTHONPATH "$HOME/.local/bin/skillspector" scan "$HOME/.hermes/skills" \
  --baseline "$BASE" --no-llm -f json -o "$SCAN_JSON" >/dev/null 2>&1
scan_rc=$?

env -u PYTHONPATH python3 - "$SCAN_JSON" <<'EOF'
try:
    with open(sys.argv[1]) as f:
        d = json.load(f)
except Exception as e:
    print(f"skillspector_watch: cannot parse scan JSON: {e}", file=sys.stderr)
    sys.exit(2)
if not isinstance(d, dict) or not isinstance(d.get('issues'), list):
    print("skillspector_watch: unexpected scan JSON shape (expected object with list 'issues')", file=sys.stderr)
    sys.exit(2)
...
EOF
filter_rc=$?
rm -f "$SCAN_JSON"
exit $(( scan_rc > filter_rc ? scan_rc : filter_rc ))
```

Rejected on purpose: accepting a bare list (the old leniency). One accepted shape means
"empty list" can only ever mean the scan found nothing. The harness is 13 assertions
against a stub binary in a fake `HOME`, covering rc 1/5 propagation, `max(scan_rc,
filter_rc)`, missing key, wrong type, bare list, malformed JSON, missing output file,
and the component-wise `.archive` filter:

```text
$ bash scripts/test-skillspector-watch.sh
PASS: scan rc 1 propagated over filter rc 0
PASS: missing issues key -> rc 2, unexpected shape
PASS: wrong issues type -> rc 2, unexpected
PASS: bare list payload -> rc 2, unexpected
13 passed, 0 failed
```

Consequence to expect, not a regression: `skillspector` exits 1 when risk exceeds the
threshold, and Hermes surfaces a nonzero script exit as a failed cron run — so the
weekly job now reports a failure on the weeks it has something to say.

## Takeaway

In a watchdog, "I could not read the output" and "the output says clean" must be
different values — never write `x or []` over parsed external JSON; check the shape,
exit nonzero, and let the alarm be the exit code.
