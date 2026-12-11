# A cleanup `rm -f` on the last line *is* the script's exit status — my weekly watcher could never fail

**Date:** 2026-12-11
**Tags:** `bash`, `exit-codes`, `cron`, `fail-closed`

## The problem

`skillspector_watch.sh` runs as a `no_agent` cron job every Monday at 09:00. Its only
job is to fail loudly: scan the skills tree against a baseline, print the new findings,
print nothing when clean. The tail of the script was:

```bash
env -u PYTHONPATH python3 - "$SCAN_JSON" <<'EOF'
import json, sys
d = json.load(open(sys.argv[1]))
...
EOF
rm -f "$SCAN_JSON"
```

The Python heredoc is the one thing that can break — the scan JSON is produced by an
external binary, and the consumer had just been hardened against a bare list or
non-dict entries, which means those crashes were known to be possible. But `rm -f`
cannot fail in the normal case, so the script's status was *rm's* status: always 0.
Hermes files a cron incident only on a nonzero exit (`Script exited with code 1` +
the traceback), so this job had no failure path at all. Checked against the ledger:

```bash
$ sqlite3 ~/.hermes/cron/executions.db \
    "select count(*) from cron_incidents where job_id='9a5c5a983c6a';"
0
```

Zero incidents in three months — which for a script whose alarm is its exit code is
not a health signal, it's an untested branch. The `rm -f` tail dated from 2026-09-11
(`git log -S 'rm -f "$SCAN_JSON"'`).

## What I tried

My first instinct was that the heredoc was the last command anyway, so a crash would
propagate. I tested exactly that — typed the failing Python into a shell and got
`rc=1`. That test proved nothing, because I had left the cleanup line out of the test:
the ordering of the *tail* is the whole bug, and I had reproduced everything except it.

The dead end is instructive on its own: a script's exit status is not "does the work
succeed", it is "what did the last command return". Reading the last three lines is
the cheapest way to check the claim:

```bash
$ git show 848c25d^:scripts/skillspector_watch.sh | tail -3
EOF
rm -f "$SCAN_JSON"
```

## What worked

Rebuild the tail order in two throwaway scripts. Both truncate a JSON file first, so
`json.load` raises `JSONDecodeError` — a real failure, not a `false`:

```bash
# old.sh: cleanup last          # new.sh: status captured first
python3 - "$TMP" <<'PY' ...     python3 - "$TMP" <<'PY' ...
PY                              PY
rm -f "$TMP"                    rc=$?
                                rm -f "$TMP"
                                exit $rc
```

```text
$ bash old.sh >/dev/null 2>&1; echo "old exit=$?"
old exit=0
$ bash new.sh >/dev/null 2>&1; echo "new exit=$?"
new exit=1
$ bash old.sh 2>&1 | tail -1
json.decoder.JSONDecodeError: Expecting value: line 1 column 13 (char 12)
```

Same failure, opposite verdicts — and the old one is the one cron reads. `rc=$?` must
be the *next* statement after the work: any intervening successful command resets it
to 0. If you prefer cleanup that always runs, an `EXIT` trap preserves the status
without needing the variable:

```bash
$ bash trap.sh; echo "trap.sh exit=$?"     # trap runs, status untouched
trap.sh exit=9
$ bash tail.sh; echo "tail.sh exit=$?"     # same failure, cleanup last
tail.sh exit=0
```

The shipped fix is the explicit form (`rc=$?` / `rm -f` / `exit $rc`), with the
deployed copy diffed against the repo to confirm cron runs the patched file.

## Takeaway

In bash the exit status belongs to the last command that ran, so never let a cleanup
step be the final line — capture `rc=$?` (or use an `EXIT` trap) between the work and
the housekeeping, or a watcher that can only fail silently will look healthy forever.
