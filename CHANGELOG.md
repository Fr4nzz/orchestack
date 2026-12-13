# Changelog

## 0.2.0 (unreleased)

- `skills/orchestrator` allows authorized dataset inspection across splits and distinguishes audits from locked
  model evaluations. Data briefs now specify which rows each operation uses.

- `watcher/watch.py`: add opt-in `periodic` check for quiet interval-throttled maintenance commands (such as
  `pendlog started` outcome backfill) that run without waking orchestrators.
- `skills/orchestrator`: clarify rule 2 so pre-registered, frozen, dev-verified one-shot locked test evaluations of any new
  candidate wave (including adaptive follow-up waves) run under act-and-report without user-sign-off gates, reserving
  the hard stop strictly for ad-hoc, un-frozen or repeated or post-test-tuned evaluations of the same candidate.
- `watcher/watch.py`: add opt-in `codex_auto_reset` check and `watch.py codex-reset` subcommand to redeem a banked
  Codex reset credit via `codex app-server` (`account/rateLimitResetCredit/consume`) when weekly usage reaches 100 %
  (0 % remaining) with at least `min_hours_to_reset` (24 h) before normal renewal, persisting the idempotency key
  before redemption, clearing stale usage cache, and waking `notify_threads` urgently.
- `skills/orchestrator`: add a plain-language user-reply rule under Reports (rule 7) so orchestrators and leads name
  experiments, splits, drafts, comments and commits in plain words instead of internal run codes, comment IDs or raw
  git commit hashes, keeping internal IDs in logs and state files.
- `skills/orchestrator`: replace soft autonomy wording with an explicit Act-and-Report vs Hard-Stop gate (rule 2,
  end-of-reply check, and `NEEDS_YOU.md` admission self-check). Orchestrators now execute reversible, in-budget
  recommendations (dev pilots, Stage 0 plans, routing/model picks, builds, roll-backable deploys) and pre-registered,
  frozen, dev-verified one-shot evaluations (no post-read tuning) without pausing for confirmation, and reserve
  `NEEDS_YOU.md` strictly for genuine hard stops (destructive deletes, ad-hoc or repeated locked-test reads,
  outward-facing actions, over-threshold model spend, or missing user-only facts).
- `watcher/watch.py` and `scripts/install.sh`: support `hpc-hold` fail-hold beacons via `watch.py add --hold-dir`,
  `jobs.hold_command`, `watch.py check-holds`, and `orchestack-hold.timer` (1-minute fast check, zero-cost no-op when
  no open job file sets `hold_dir`). Wakes the job owner urgently with rescue commands while `HOLD_ON_FAIL` is active.
- `retro/scan.py`: also scan Antigravity transcripts (`~/.t3*/userdata/providers/antigravity/*/antigravity-acp/brain`
  and `~/.gemini/antigravity*/brain`, `transcript.jsonl` only), resolving workspaces from `conversation_summaries.db`,
  normalising `mcp_<server>_<tool>` and `call_mcp_tool` names, and catching non-zero backgrounded `run_command` exits.
- `watcher/watch.py`: `watch.py lead --thread <id> --remove` now writes a closed marker in `leads/removed/` so the
  `Lead:` title fallback does not re-adopt a finished lead (and drops any held outbox wake for it). Also tightened
  `ids_conflict` and `lead_report_sent` so T3 thread links, bare UUIDs, count adjectives, extra metrics on a shared
  deliverable, and turn-end echoes of a `work continues` send no longer fire false "did not relay" wakes.
- `skills/orchestrator`: clarify in the wait block that `t3_background_wait` must be called in the next message with
  the ID returned by the background Bash call, never in the same tool-call block.
- `skills/sol-loop`: when a critic's quota is spent, do not queue or schedule reviews for its reset (avoid draining the
  fresh quota on reset). Use the fallback other-vendor critic in `local.md`, record the models used and close.
- `scripts/install.sh` and `scripts/check_drift.sh`: also link and check `~/.gemini/antigravity-cli/skills` when
  `~/.gemini` exists (or `--antigravity` is passed), so Antigravity and T3 Code's `$` skill picker stay synced.
- `orchestrator` wait block: a chat whose shell tool returns before a foreground command ends (Antigravity) skips
  the shell loop, registers scheduler jobs with `watch.py add --thread` at once and ends with `waiting:`.
- `hooks/memory_gate.py`: reads memory twice more over `recheck_s` (default 3) before denying, keeps the whole hook
  to a 3.5 s deadline, and names the largest processes by their command (`node 1.6 GiB (pid 1234)`).
- `retro/scan.py` and `skills/retro`: a weekly retro of the tool errors agents worked around. The scan (stdlib, no
  model calls, about 30 s a week) clusters failed tool results from Claude Code and Codex transcripts by category,
  tool and owner (this PC, configured owners such as an app assistant, each project repo), leaves out fine cases and
  writes a private digest with counts, the change since the previous week's digest and 3 redacted examples per
  cluster. It reads the shell and MCP results inside Codex `exec` scripts one result at a time.
- `scrub_check.sh --unpushed`: also checks the lines that unpushed commits added, and ids are caught by their first
  three groups.
  `install.sh --retro` adds a systemd `--user` timer for Mondays 06:00. The skill proposes at most 3 fixes per
  owner, tool first and CLAUDE.md last, and sends them to the owner's orchestrator or the maintainer.
- `watcher/wait_for.py`: waits for a check command inside one tool call (`--every 30 --timeout 420`) instead of
  `sleep` and then a check. Checks go on until the timeout (the wait halves when less than an interval is left),
  each check gets only the time left, a success after the timeout counts as a timeout, and a check past it, or
  running when wait_for is stopped, is killed with its children.
- `skills/ui-loop`: a UI improvement loop distilled from several runs (owner taste, viewport shots and metrics,
  a hands-on pass acting as the user, two critics per round with rotating lenses, one implementer, re-measure), with
  `references/principles.md`, brief templates, and `scripts/ui_shoot.mjs` + `ui_metrics.js` (contrast, taps,
  overflow, focus rings, console errors per view).
- `watch.py pace`: per account, weekly use against an even pace (100 % over 7 days), hours to the reset and what to
  do (behind: spare capacity for approved or queued work, near the reset: use what is left, ahead: no optional
  work). The usage check also wakes once per cycle when an account nears its reset with capacity unused
  (`use_before_reset_h`, `use_before_reset_below`). Orchestrator rule 3: budgets follow the pace, not fixed caps.
- `watch.py lead --thread <id> [--parent <id>] [--remove]`: records a launched lead's parent, which T3 leaves out
  of the lineage, so a failed, stuck or approval-waiting lead, or a report it ended with but never sent, wakes the
  parent. Orchestrator rule 11 now launches leads for long lanes when the user grants standing permission, with a
  second brief block for leads (send only final reports).
- `watcher/watch.py`: change-only watcher on a 15-minute systemd `--user` timer, no model calls. Checks for
  cluster jobs (job files, owner thread woken), failed, waiting or stuck T3 children (parent woken), low disk,
  weekly usage reset or behind pace (backlog prompt), unanswered `decision:` messages, and a host-online copy hook.
  Wakes through `t3 thread send` or a scheduled-task webhook, one per change, rate-limited, quiet hours, dry run.
- Watcher `usage.accounts`: further plan accounts read from the same meter output, each with a unique name, its own pattern, weekly
  reset, pace and state. Their wakes start with `[name]`, and a broken entry is skipped without blocking the first account.
- Watcher `decision` check: a child whose last message is a `decision:` that never reached its parent (T3 relays
  only turns the delegate task started, not turns started by an outside send such as a jobs wake) wakes the parent
  once after 30 min idle. Its first run records without waking. It also covers `done:`, `failed:` and `handoff:`
  (first run after the upgrade records those without waking), and a report the child sent the parent itself during
  that turn counts as delivered.
- Watcher `jobs` wakes tell a child owner to send its result to its parent with `t3_thread_send` (mode "queue"),
  naming the parent from the job file's optional `"parent"` key or the thread's lineage.
- Watcher `jobs`: a job the cluster no longer lists counts as ended at once (was: nothing decided for 12 h, then an
  `unknown:` wake), so jobs that finish during an outage still wake their owner once. Optional `lookup_command`
  (with `watcher/lsf_job_states.sh` for LSF: `bjobs -a`, `bacct`, `bhist`) reads how they ended.
- Watcher `decision`: a child's own `t3_thread_send` to its parent counts as delivered when it comes after the
  child's message, or earlier in the turn as a report with a subject (`handoff (s05): ...`).
  The subject may also come first when bold, dash-separated or a code-like token (`cls-freeze handoff: ...`,
  `**Retrain stage** - done:`). Free prose before the word (`Download done: now training`) and negations
  (`not yet done:`) stay progress, so they cannot silence the real report.
- Watcher `decision`: a T3 relay of a turn that a `t3_thread_send` started (`...%3Athread-send%3A<uuid> [completed]`)
  counts as delivered: the watcher matches the send ids (everything after `thread-send:`) of the messages that
  started the child's recent runs, not only the delegate task id (a false "not relayed" wake on 5 Nov).
- Watcher `decision`, rule for progress endings: `noted:` (a progress-only turn) and `waiting: <job ids>` (a long
  wait) never wake the parent. A `handoff:` from a child that owns an open job file is the old ending of a long wait
  and stays quiet too (the jobs wake restarts the child). Every other unrelayed `handoff:` still wakes the parent,
  whoever started the turn. The orchestrator skill's rules 7 and 8 now end long waits with `waiting:`.
- Watcher `decision`: a child whose last message is a `waiting:` naming cluster jobs (`waiting: <ids>`, `job 4101`,
  `Job <4101>`) that no job file lists (open, ended or moved to `done/`, any owner) is woken itself, once, and told
  to register exactly those jobs with `watch.py add`. A `handoff:`, a wait naming no job, or one naming a background
  wait or `Monitor` stays quiet.
- `watch.py add --expect-min N --max-pend-h H` (both optional): the jobs check wakes the owner once when a job still
  runs at twice its expected runtime, counted from the first time the watcher sees it running (a straggler) or still pends H hours after registration. `jobs.running_states`
  and `jobs.pending_states` default to LSF and SLURM words.
- Watcher `jobs`: before waking a job file's owner, the watcher checks the T3 thread is not deleted (a thread missing
  from the database may live in another T3 and still counts). If it is deleted, its
  parent (the file's `parent`, the lineage, else the orchestrator) is woken once with "orphaned jobs <ids> (thread
  gone)" and gets the file's later wakes.
- Watcher `expiry`: one alert per expiry, to the owner of the oldest open job file, instead of one to every owner
  (two lanes ran the login script at once).
- Watcher `expiry` check (opt-in): a login whose validity (`command` + `pattern`, e.g. `tsh status`) has less than
  `warn_minutes` left, or no longer matches the pattern, wakes the orchestrator once.
- Watcher `expiry` runs only while a job file is open and wakes the owner of the oldest open job file instead of the
  orchestrator (`"only_with_jobs": false` keeps the old always-on check). It no longer wakes a large orchestrator
  every few hours when no job runs.
- Watcher job files from any project: the shared `~/.local/state/orchestack/jobs/` and `jobs.globs` join the
  project list and `jobs.dirs`. `watch.py add --job <id> ...` writes a job file there, taking the thread from
  `$T3CODE_THREAD_ID`, so a worker needs neither a configured project nor its own thread id.
- `bulk-image-review`: new section "Geometry checks are not label checks": for spatial correctness, measure parts not
  the outline, review the critical region at full resolution, build known-answer cases, and leave one page of crops
  for a human spot check, whose feedback overrides the agent's checks. One worked example.
- `sol-loop`: a recurring symptom means finding the shared cause, no "does not scale" decline without counting the
  items, a `Ground truth:` line in the brief, and spatial or domain-judgement output checked only by the worker's
  own metrics is labelled "unvalidated" (a label, not a stop).
- `orchestrator`: one owner per lane, other chats forward feedback to it instead of dispatching.
- `scripts/install.sh --watcher` installs and enables the timer (off by default). `--uninstall` removes it.
- `orchestrator` skill: the watcher replaces AI scheduled checks (one-off projected-finish wakes only), long waits
  write a job file, and a new Backlog section defines `.work/orchestrator/IDEAS.md` and the backlog prompt.

## 0.1.0 (2026-11-01)

- `orchestrator` skill: the orchestrator playbook, generalised, with a "Becoming an orchestrator" section and new
  rules from two usage audits: re-read the installed skill after every compaction or resume and before any brief,
  progress is not news (only `decision:`, `done:`, `failed:`, `handoff:` go up, FYIs to a notes file), one
  scheduled wake for cluster waits, no schedules just because children exist, fresh workers for big chats,
  `t3_thread_launch` for long waits as an opt-in, and a free-RAM check before local work.
- `sol-loop` skill: one review loop replacing a single-critic loop. Two
  independent critics every round (GPT Sol + a fresh Opus) for code, writing, analyses and UI.
- `bulk-image-review` skill: moved in and generalised.
- `hooks/role_card.py`: SessionStart role card for orchestrator and lead chats (thread-id registry or T3 title).
- `hooks/memory_gate.py`: PreToolUse deny on `Agent`, `delegate_task` and `t3_thread_launch` when free RAM is low.
- `scripts/install.sh` (with `--dry-run`, `--uninstall`, `--keep-old`), `scripts/check_drift.sh`, scrub check,
  lint, pytest suite.
