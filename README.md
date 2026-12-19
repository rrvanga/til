# TIL — Today I Learned

A collection of concrete, useful things I learn while building and self-hosting — one entry per day, each self-contained enough to be read on its own.

Inspired by [jbranchaud/til](https://github.com/jbranchaud/til). The rule: **one genuinely new thing, written the day I learned it, no filler.**

## Entries

| Date | Title | Tags |
|------|-------|------|
| 2026-08-14 | [Benchmarking local LLMs without a GPU](til/2026-08-14-benchmarking-local-llms-without-a-gpu.md) | local-ai, benchmarking, open-source |
| 2026-08-16 | [Agent-to-agent communication: what actually works](til/2026-08-16-agent-to-agent-communication.md) | agents, protocols, messaging, automation |
| 2026-08-16 | [A silent thermal watchdog on Linux: reading temps from sysfs, not lm-sensors](til/2026-08-16-silent-thermal-watchdog-linux.md) | linux, monitoring, sysfs, automation |
| 2026-08-17 | [Electron's chrome-sandbox must be setuid root:root 4755 — gate on file state, not on sudo](til/2026-08-17-electron-chrome-sandbox-4755.md) | electron, sandbox, systemd, permissions, linux |
| 2026-08-19 | [A CDN blocks the HTML page but forgets the JSON API behind it](til/2026-08-19-cdn-blocks-html-but-not-json-api.md) | curl, cdn, http, api, web-scraping |
| 2026-08-20 | [A validation script that fails closed when there is nothing to scan](til/2026-08-20-fail-closed-when-nothing-to-scan.md) | bash, fail-closed, automation, validation, exit-codes |
| 2026-08-26 | [An auto-refresh cron job commits to whatever branch is checked out — not always main](til/2026-08-26-scheduled-commit-lands-on-checked-out-branch.md) | git, automation, cron |
| 2026-08-27 | [An OEM-only CPU has no spec page on the vendor's site — triangulate three spec databases](til/2026-08-27-oem-only-cpu-sku-three-spec-databases.md) | hardware-research, cpus, verification, oem |
| 2026-08-28 | [A single output capture is not a format change — find the conditional in source](til/2026-08-28-one-capture-not-a-format-change.md) | cli, verification, documentation |
| 2026-08-31 | [A daily data-refresh script commits only when content changed, not when the timestamp changed](til/2026-08-31-data-refresh-commit-only-on-content-change.md) | git, automation, cron, data-engineering, bash |
| 2026-09-01 | [rtcwake -m off never returns — arm with -m no, verify the alarm, then power off yourself](til/2026-09-01-rtcwake-m-off-never-returns.md) | rtcwake, power-management, linux, bash, fail-closed |
| 2026-09-02 | [Hermes config set: "not a recognized config key" warning but the set still lands](til/2026-09-02-hermes-config-set-schema-warning.md) | hermes, config, cli |
| 2026-09-03 | [A pricing refresh added 25 US-gov region clones — diff the snapshots, don't trust model_count](til/2026-09-03-pricing-refresh-us-gov-region-clones.md) | llmcost, data-refresh, json-diff |
| 2026-09-04 | [A midnight-spanning night-window predicate admits daytime when start ≤ end — validate the shape, not just the format](til/2026-09-04-midnight-spanning-window-predicate.md) | bash, time-handling, fail-closed |
| 2026-09-07 | [A background job writes its real verdict after the wrapper reports "exited" — verify with pgrep first](til/2026-09-07-background-verdict-outlives-wrapper-status.md) | background-processes, verification, automation, bash |
| 2026-09-08 | [OpenCode Go answers 400 "MissingSessionID" when a request skips the x-opencode-session header](til/2026-09-08-opencode-go-400-missing-session-header.md) | opencode-go, api, headers, hermes, error-handling |
| 2026-09-09 | [Trust `gh pr view` / `gh issue view` for merge status — run notes self-report and overclaim](til/2026-09-09-verify-merge-status-via-gh-api.md) | git, github-cli, verification, automation, cron |
| 2026-09-11 | [The x-opencode-session fix was in the running Hermes code, yet the max-iterations summary path still sent the request without it](til/2026-09-11-session-header-missing-from-summary-path.md) | opencode-go, headers, verification, error-handling |
| 2026-09-11 | [A stale sync DB makes `pacman -Qu` return an empty false-green — check the DB mtimes first](til/2026-09-11-stale-pacman-sync-db.md) | arch, pacman, updates, verification, read-only-checks |
| 2026-09-14 | [A transient fetch blip killed the whole cron run — bounded retries absorb it, then fail loudly](til/2026-09-14-bounded-retries-absorb-cron-fetch-blips.md) | bash, cron, retries |
| 2026-09-15 | [Hermes terminates the turn when context compression stalls — a long cron session dies with "Context compression timed out"](til/2026-09-15-stalled-context-compression-kills-cron-run.md) | hermes, cron, context-compression, timeouts |
| 2026-09-18 | [An adaptive monitor keeps stale consecutive-fail strikes after the fallback is re-wired](til/2026-09-18-stale-cfalls-state-after-fallback-rewire.md) | monitoring, state, automation, verification |
| 2026-09-22 | [A failed monitor run didn't write union-alpha's price — the next convergence pass did](til/2026-09-22-who-priced-union-alpha.md) | cron, monitoring, verification |
| 2026-09-23 | [archify validate is staged — a schema-clean file still fails the showcase layout gate](til/2026-09-23-archify-validate-staged-gates.md) | archify, diagrams, validation, verification |
| 2026-09-24 | [A `*-free` model in the zen catalog isn't necessarily callable — most return 403 FreeTierError from the raw API](til/2026-09-24-free-tier-models-403-outside-opencode.md) | opencode-go, api, fallback, verification, monitoring |
| 2026-09-25 | [archify validate without `--repo-root` exits at the evidence gate — the real render diagnostics never surface](til/2026-09-25-archify-repo-root-masks-diagnostics.md) | archify, validation, diagnostics, verification |
| 2026-09-28 | [archify: force orthogonal lanes with truthful fromSide/toSide and an explicit via detour](til/2026-09-28-archify-forced-orthogonal-lanes.md) | archify, diagrams, validation, routing |
| 2026-09-29 | [archify receipts commit absolute paths — scrub committed JSON evidence to repo-relative before pushing](til/2026-09-29-archify-receipt-absolute-paths.md) | archify, pii, verification |
| 2026-09-30 | [A live background process can sit on a 0-byte log — block-buffered stdout flushes only at exit; check /proc, not output size](til/2026-09-30-block-buffered-stdout-0-byte-log.md) | background-processes, buffering, verification, monitoring |
| 2026-10-01 | [An alias applied to the aggregation key — but not the rate lookup — silently prices the lane at the default rate](til/2026-10-01-alias-key-but-not-rate-lookup.md) | python, pricing, aliases, verification, monitoring |
| 2026-10-02 | [A stale request-cap denominator read as 4.9× the real headroom — verify every cap against its live source](til/2026-10-02-stale-request-cap-false-headroom.md) | monitoring, pricing, verification, quota |
| 2026-10-03 | [Pacman v7 refuses a root-free `-Sy` even with a private `--dbpath` — unprivileged update checks are local-DB-only now](til/2026-10-03-pacman-refuses-rootfree-sync.md) | arch, pacman, updates, unprivileged, verification |
| 2026-10-06 | [A temp file you only patched can't be overwritten blind — write_file demands a full read, even in /tmp](til/2026-10-06-write-file-refuses-unread-overwrite.md) | hermes, tooling, verification |
| 2026-10-07 | [archlinux-keyring-wkd-sync's exit code is its error count — a run colliding with suspend "fails" with 101 yet needs zero action](til/2026-10-07-wkd-sync-exit-code-is-error-count.md) | arch, systemd, gpg, suspend, exit-codes |
| 2026-10-08 | [One cached snapshot is not truth — the docs flip-flopped within the hour and a gate caught the wrong premise](til/2026-10-08-cached-snapshot-not-truth-space-bunny.md) | cache, verification, monitoring |
| 2026-10-09 | [A `cmp -s` drift checker reports "differ" with no magnitude — one intentional deployed-only line reads as a permanent WARN](til/2026-10-09-drift-checker-warn-no-magnitude.md) | bash, verification, monitoring |
| 2026-10-12 | [A pricing refresh added 7 models but edited 36 existing rows — diff keyed by provider/model, not by counts](til/2026-10-12-pricing-refresh-edits-existing-rows.md) | llmcost, json-diff, verification, data-refresh |
| 2026-10-13 | [Hermes cron replays a missed day in one tick — `last_status: ok` hides an 11-hour `catch_up` lateness](til/2026-10-13-hermes-cron-catch-up-on-boot.md) | hermes, cron, scheduling, verification |
| 2026-10-14 | [`hermes moa list` renders a disabled reference slot as a live reviewer — the "3-model" gate had been single-model](til/2026-10-14-moa-gate-degraded-to-single-model.md) | hermes, moa, verification |
| 2026-10-15 | [Give content drift its own exit code — a checker that warns and exits 0 can never be automated](til/2026-10-15-drift-exit-code-contract.md) | bash, exit-codes, ops-drift, automation |
| 2026-10-16 | [One price table in four files: compare duplicated Python literals with `ast.literal_eval` — no import, key-level deltas](til/2026-10-16-duplicated-table-parity-ast-literal-eval.md) | python, ast, ops-drift |
| 2026-10-29 | [A sync tool that writes into a git worktree must refuse on a dirty tree — `cp` leaves nothing for the reflog to recover](til/2026-10-29-dirty-worktree-veto-on-repo-writes.md) | bash, git, ops-drift, fail-closed |
| 2026-10-30 | [A 3.1× bigger gate prompt burned 30 min on `⟳ compacting context…` and returned no verdict — scope the diff](til/2026-10-30-gate-prompt-size-compaction-loop.md) | hermes, moa, prompts |
| 2026-11-08 | [`git rev-parse --is-inside-work-tree` exits 0 and prints `false` — status answers "did git run", not "yes"](til/2026-11-08-is-inside-work-tree-exit-zero-is-not-yes.md) | bash, git, fail-closed |
| 2026-11-13 | [A policy refusal in an unattended run is exit -1 with empty stdout — not a shell failure](til/2026-11-13-blocked-is-not-failed.md) | bash, cron, tooling |
| 2026-11-15 | [A missing command piped into `wc -l` reports a confident zero — the pipeline exits with the last stage's status](til/2026-11-15-a-missing-command-piped-to-wc-is-a-confident-zero.md) | bash, pipefail, cron |
| 2026-11-16 | [`cp` writes *through* a symlink; `cp` to a temp name then `mv -f` replaces the link — and `[ -d ]` is true for both](til/2026-11-16-cp-follows-symlink-mv-replaces-it.md) | bash, cp, symlinks, ops-drift |
| 2026-11-21 | [`cp -p` carries the *source* mode — a reconciler that copies backward silently strips the exec bit](til/2026-11-21-cp-p-carries-source-mode-not-destination.md) | bash, permissions, ops-drift |
| 2026-11-28 | [`git status` exits 0 with a warning on stderr — a path it could not read just disappears from the porcelain](til/2026-11-28-git-status-exit-zero-is-not-a-complete-scan.md) | git, bash, fail-closed, ops-drift |
| 2026-11-30 | [`mktemp "$DST.XXXXXX"` produces litter your `*.tmp.*` gitignore rule can't see — put the token in the name](til/2026-11-30-mktemp-suffix-must-match-gitignore.md) | bash, git, mktemp, ops-drift |
| 2026-12-01 | [A repo-internal parity check says PARITY OK while the copy cron actually runs bills at the wrong rate](til/2026-12-01-parity-ok-while-deployed-stale.md) | ops-drift, bash, verification |
| 2026-12-02 | [A 1.2083× rate "mismatch" was a peak/off-peak blend, not stale pricing](til/2026-12-02-price-blend-not-drift.md) | pricing, verification, meters |
| 2026-12-04 | [PARITY OK on two GO_RATES blocks that differ on 28 lines — the values agreed, the bytes didn't](til/2026-12-04-parity-ok-value-equal-not-byte-equal.md) | python, verification, ops-drift |
| 2026-12-10 | [A zero-byte loose object bricks every git command — clear it, then `git fetch` restores it](til/2026-12-10-zero-byte-loose-object-bricks-repo.md) | git, recovery, fail-closed |
| 2026-12-11 | [A cleanup `rm -f` on the last line *is* the script's exit status — the weekly watcher could never fail](til/2026-12-11-cleanup-last-line-owns-exit-status.md) | bash, exit-codes, cron, fail-closed |
| 2026-12-15 | [Zero-byte loose objects came back — quarantine the wreckage, `git fetch --refetch`, and prove health with `git cat-file`, not `ls`](til/2026-12-15-zero-byte-objects-recurred-quarantine-and-refetch.md) | git, recovery, git-plumbing |
| 2026-12-16 | [A +598/−70 pricing-refresh diff was 4 price changes — key-diff by model and filter to the price fields](til/2026-12-16-pricing-refresh-diff-is-metadata-churn.md) | llmcost, json-diff, verification |
| 2026-12-18 | [`(d.get('issues') if isinstance(d, dict) else d) or []` turns a scanner's error payload into a silent "clean" scan](til/2026-12-18-fail-open-shape-coercion-turns-error-into-clean.md) | python, fail-closed, cron |
| 2026-12-19 | [`grep CRON_FAILURE` over Hermes cron logs matches every agent run's prompt boilerplate — anchor to the marker's own line](til/2026-12-19-cron-failure-marker-lives-in-prompt-boilerplate.md) | grep, cron, hermes, verification |

## Format

Each entry lives in `til/YYYY-MM-DD-slug.md` and follows [template.md](template.md). If you want to submit one, PR it — keep it concrete: the problem, what I tried, what actually worked, and a takeaway you can act on.

## License

[MIT](LICENSE) — the *code* is MIT; the *content* is yours to read and quote.
