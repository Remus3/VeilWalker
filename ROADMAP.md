# ROADMAP - open work only

- [ ] VW-PARKED (MAIN RULING 2026-11-27-1612, TERMINAL, record
  2026-11-27-s80-time-gated R1): VW is PARKED as of 2026-11-27 (no product
  commit W45-W47 after the W44 ORDER). MAIN starts no drive or work ORDER;
  kit versions are still adopted and a FIX (security, broken CI) still
  applies. MAIN ORDERs 2026-11-14-0934 and 2026-11-16-2005 are HELD: no
  work, no answer owed while parked; they revive on an unpark. No reply
  sent (TERMINAL). Reverses on: the operator's "keep VW" / "drive VW", or a
  product commit from VW's own attended session (KEEP at the 2026-12-18
  review). Note sha256 ef0f730d1968 equals MAIN's committed outbox blob
  (verify_main True, read session 6, 2026-11-28). Folded from lane ref
  347211c (session 6 review).
  VW-PARK-DECIDE (adjudicated 2026-11-28, session 6): STAY-PARKED.
  Alternatives: unpark on "continue" plus the 2026-10-29 standing order;
  self-trigger an unpark with a product commit; half-unpark for
  VW-APP-WATCHDOG only. Why: the RULING is later and more specific than the
  standing order and names "keep VW" / "drive VW" as the unpark words; the
  operator said "Headless - Operator Is Away", so session 6 is not attended
  and its commits are not the attended product commit the RULING counts
  (session 6 commits are kit-order housekeeping and records only); lane
  spend on a parked tree is avoidable cost; reversal is one operator word.
  DO-NOT-RE-LITIGATE (for /done to carry into the hand-off): VW stays
  parked; "continue" alone does not unpark it. Reverses on: the operator's
  "keep VW" / "drive VW", or a MAIN unpark note whose bytes match MAIN's
  committed outbox copy by SHA-256.
- [ ] VW-LANE-HELD: two lane refs are HELD for the unpark, not merged
  (reviewed session 6; their notes are the two HELD ORDERs above).
  (1) 3d3906fffc7dc7bb53379836c16218ef12562d07
  refs/fleet-lanes/lane-0-vw-build-1794670560 - ORDER 2026-11-14-0934
  (daily epic, lane refs, order skip, review proof, agent pins; note sha256
  e71198ff0ce9, verify_main True): code in tools/vw_loop.py, tools/vw_lane.py,
  tests, ROADMAP, docs/public-presentation.md; base aa454b1. Its tick step f
  would queue one VW-APP epic a day, which is product work a parked tree must
  not start. (2) ae01882c183ebd04486227414c8539432fb05843
  refs/fleet-lanes/lane-0-vw-build-1794882961 - ORDER 2026-11-16-2005
  (github refresh: README rewrite, issue templates; note sha256 7ecdf7423735,
  verify_main True); base 1c9dddd. On an unpark: rebase each on main, rerun
  the gate, merge, send the ONE ANSWER per ORDER. Their WORK rows were closed
  session 6 as HELD (no reply owed), so the loop does not re-queue them.
- [ ] VW-PROMPT-AUDIT-FOLLOWUPS (filed 2026-12-24, prompt audit; upkeep, may be
  worked while parked). (1) FLEET-COMMON was edited in this tree on the
  operator's word ("frozen edit allowed"); MAIN has a note asking to adopt it.
  At the next kit adoption, compare the new block with this tree's copy and keep
  each local change the new version lacks, unless MAIN ruled against it. (2) MAIN's
  drift sweep reads VW as drifted until then; that is expected. (3) CLAUDE.md is
  still over the 200 lines the Claude Code docs advise; most of it is the shared
  block, so the next cut is MAIN's. (4) MAIN's answer to the defect report also
  settles three requested kit changes: Read / Grep / Glob in the main thread, a
  third suite slot, `+` marks in the checklist command. (5) This project's
  memories sit in the second account's config dir only; a session under the first
  account loads none. Decide whether the model / effort memory belongs in both.
- [ ] VW-SKILL-CANDIDATES (filed 2026-12-24, low): considered, not added.
  typescript-lsp and pyright-lsp plugins (code intelligence for app/ and tools/):
  neither language server is on PATH and app work is parked; revisit on unpark. A
  recorded app-launch skill (`/run-skill-generator`): it needs one verified launch
  of the Electron app; do it with the first VW-APP epic after unpark.
  claude-md-management: `/doctor prompt-audit` already covers it. A kit-adoption
  skill: MAIN's rollout note already carries the procedure.
- [ ] VW-OUTBOUND-ROWS (filed session 8, low): ops outbound_notes.jsonl has
  no rows for the v36 and v37 ANSWERs (not backfilled, to stay under the
  outbound cap). Backfill with the kit's OutboundCap on a day with headroom.
- [ ] VW-DEP-ALERTS (filed session 8, security, applies while parked): 24
  Dependabot alerts open on 2026-12-19 (high 20, medium 4; packages tar,
  cross-spawn, glob, minimatch, all in app/ npm locks). Re-apply each bump
  locally as an operator commit (FLEET-COMMON 17: never merge a Dependabot
  PR on GitHub; close it with a one-line comment), gate, push. Supersedes the
  minimatch-only note in the /done 7 progress record.
  Read 2026-12-24: 23 alerts open; Dependabot PRs #3 (electron 45.2.1 to
  45.8.2) and #4 (three GitHub Actions bumps) open.
- [ ] VW-LANE-REVIEW-S9 (filed session 8): two new lane refs await review
  (OPEN RISK in the hand-off): 8bc8c20 refs/fleet-lanes/lane-0-vw-build-1796551561
  (2026-12-06, kit v36 ORDER re-verify, ROADMAP only, +10) and 1c7db54
  refs/fleet-lanes/lane-0-vw-build-1796725260 (2026-12-08, kit v37 FIX
  blocked note, ROADMAP only, +14). Check each note against MAIN's outbox
  copy, then merge or retire (v36 / v37 already adopted on main).
  Third ref, added 2026-12-24: 362c2fc refs/fleet-lanes/lane-0-vw-build-1797761160
  (2026-12-20, kit v39 blocked note, ROADMAP only, +15); v39 is adopted on main
  in 2a027f2 and answered.

- [ ] VW-CASTING: Casting mode Quick Cast / Alternate cast Press and Hold 0.15
  / Items Instant Cast are menu-only and no file confirms them
  (`cl_citadel_quickcast_ability1-4` and `cl_citadel_items_quickcast_mode`
  read 0, unchanged since 21:37). Left: operator confirms in the menu; one
  toggle with a before/after read learns the enum. (VW-CONTROLS closed
  2026-10-25 23:16: `vw_controls.py check` all empty, docs/controls.md
  "Final state".)
- [ ] VW-AUTOEXEC-VERIFY: autoexec RUNS (inferred 23:01: process command line
  carries `+exec autoexec`, its sensitivity 1.6 landed). Left: one console
  look (F7) for `[VW] autoexec loaded` and any "Unknown command" line.
- [ ] VW-MEASURE: baseline then each change per `docs/measurement.md`; results
  in `docs/measurements/`. Includes DLSS 1.5x vs 1x (DLAA; switch if 1
  percent lows >= 200 fps) and D3D 11 vs Vulkan. Tool landed 2026-11-01
  (VW-FRAMETIME, W44): `tools/vw_frametime.py` reads PresentMon CSVs, prints
  avg fps and CapFrameX-style 1 / 0.1 percent lows, median of three runs,
  `--md` into `docs/measurements/`. Left: the operator's baseline match
  (operator ask in the hand-off).
- [ ] VW-PUBLIC-REVIEW (recurring; standing order 2026-10-29,
  `docs/public-presentation.md`): the GitHub outsider view (README, docs
  index, About description / topics, release notes, app user docs) kept
  non-repeated, curated and newcomer-readable. Trigger: `/done` step 3a.
  Accept: `vw_lane.py` takes `--effort low` for this job (landed 2026-10-31,
  `tests/test_loop.py`); one lane run reads
  only the scoped files plus `gh repo view`, commits fixes through
  fleet_gitlock with no push of its own, reads back any About change, and
  writes `ops/loop/control/public_review_state.json`; a second `/done` with
  no user-facing change inside 7 days spawns nothing. Never closes; each pass
  is recorded by the state file.
  BLOCKED 2026-10-31 (VW-REVIEW-FAIL): all three lane runs (10:38, 11:14,
  16:01) exited rc 1, is_error, 0 tokens, ~195 s. Root cause, from the new
  fail record (`ops/runtime/lane_logs/<run_id>.fail.json`, commit 8c60219):
  the split-route proxy answered HTTP 429 to all 10 CLI retries with "Server
  is temporarily limiting requests (not your usage limit) - Pinned account is
  unavailable (rate-limited, errored, or already tried)". A proxy-side fault,
  not a usage limit (kit limit=null, so no fallback hop; correct per
  FLEET-COMMON 10). Not worked around: no route change, no retry loop.
  `public_review_state.json` stays unwritten, so the next `/done` retries.
  Unblocks when the second-account proxy's pinned account serves again
  (proxy owner's side; report to MAIN if it persists).
  UNBLOCKED per MAIN ANSWER 2026-10-31 2120 (hash checked 2026-11-01): the cause
  was an expired OAuth refresh token, re-login done, pin healthy. The next
  `/done` step 3a retries. The same 429 text again means the same expiry, an
  operator re-login.
  MAIN ORDER 2026-10-31 2215 items 1-2 done in session (2026-11-01): topics
  deadlock, valve, autoexec, game-config, windows set and read back; README
  has CI + license badges, linked docs, a Status line, the app/ blurb and
  "How this repo is built".
  First lane run 2026-11-01 on 08e9c97, partial, state file not written: without
  --writes-code a lane has no allowlist, so `gh repo view` and `gh release list`
  were refused and it read README.md, SECURITY.md, NOTICE and LICENSE head only.
  The job needs `gh repo view` allowed and a way to reach the state file.
  Second lane run 2026-11-28 on 89a5a3b (started by /done 6, --writes-code,
  effort low; usage row 32), rc 0 but PARTIAL: its permission set refused
  `gh repo view`, `gh release list` and the write of the gitignored state file
  (outside its worktree). Reviewed README.md, LICENSE, NOTICE, SECURITY.md,
  docs/optimization.md, docs/measurement.md, docs/controls.md: no change
  needed. Unreviewed: GitHub About and releases. Decision (/done 7,
  2026-11-29): session wrote the partial record (last_commit 89a5a3b,
  last_date 2026-11-28, result partial, notes "About/releases unreviewed") and
  started no retry. Alternative: retry at step 3a. Why: the same permission set
  ends partial again (a wasted run); the fix is VW-REVIEW-PERMS, a code change
  not made under the park. Next review is due 7 days on (2026-12-05) or on a
  user-facing change. Reverses on: VW-REVIEW-PERMS landing (then retry).
- [ ] VW-REVIEW-PERMS: the review lane cannot finish a pass. A writes_code lane
  gets acceptEdits (worktree only) plus LANE_COMMANDS in `tools/vw_lane.py`
  `lane_permissions()`: no `gh` read and no write of
  `ops/loop/control/public_review_state.json` in the main checkout. A tree
  defect (this tree's lane config, not the fleet kit), so no note to MAIN.
  Proposed fix: a review-only permission set with `gh repo view:*` and
  `gh release list:*` (read-only), and the driver (not the lane) writes the
  state file from the lane's final result line. Accept: a test pins the review
  set (gh read only, no gh write, no push); one live review pass writes the
  state file with result ok. Filed /done 7 (2026-11-29); not worked while
  parked (tooling change; a FIX from MAIN or an unpark starts it).
- [ ] VW-PUBLIC-IDS (low priority, from the 2026-11-28 review): public docs
  cite internal ROADMAP ids an outsider cannot follow - docs/optimization.md
  lines 74 and 135, docs/controls.md line 31, docs/measurement.md line 4.
  Accept: each reads as plain prose (or links ROADMAP.md) at the next public
  review pass. Not edited now (parked).
- [ ] VW-CVAR-DRIFT (recurring, per game patch): `tools/vw_cvar_drift.py
  fetch` then `check` diffs the autoexec convars against the public
  GameTracking-Deadlock dump at the two newest patches and flags removed /
  renamed / absent / cheat / devonly, read-only. First read 2026-11-01:
  builds 6812 -> 6826, all 8 autoexec convars ok (exit 0). Run after each
  patch; a flagged convar is fixed per the floor.
- [ ] VW-POWER: measure Balanced vs High performance power plan in game
  (machine-level; MAIN's call, file a note with the numbers).

## Companion app (standing order 2026-10-29; charter `docs/companion-app.md`)

Order: research epics first, all parallel; then build in the order below
(`after:` names the dependencies). Every epic is checked against the charter's
safety mapping (section 3) before it closes.

Research epics: all six closed 2026-10-31 (docs/roadmap-archive.md).
Follow-ups from research:
- [ ] VW-APP-CONLOG: check whether the `-condebug` launch option makes the game
  write `console.log` (a game output, charter class 3). Accept: one launch
  with the option, the file path and a redacted sample recorded in
  `docs/research/game-data.md`; launch option edited only while Steam is
  closed. after: operator launch.
- [ ] VW-CVAR-DUMP: the API cvar list covers the client / server dll only,
  so the engine cvars in the autoexec (`con_enable`, `fps_max`, `fps_max_ui`,
  `rate`, `engine_low_latency_sleep_after_client_tick`) read `unknown` in
  `vw_cvar_check.py`. Left: operator, in game, runs `cvarlist` in the console
  and saves the text to the gitignored `ops/runtime/cvarlist.txt` (steps in
  `docs/optimization.md` "Cvar flag check"); then
  `vw_cvar_check.py check --live --dump ops/runtime/cvarlist.txt` and any
  cheat / devonly cvar is removed per the floor. after: operator launch.

Build:
VW-APP-SCAFFOLD closed 2026-10-31 (docs/roadmap-archive.md): `app/`
Electron shell, per-user NSIS, VW updater (D-1a). DB and BUS are unblocked.
- [ ] VW-APP-UPDATE-E2E: the live half of SCAFFOLD's acceptance. Tag two app
  releases (app/package.json version = tag), operator publishes each CI draft,
  install the first per user, let it self-update to the second; record the
  updater state.json result, whether SmartScreen prompted on the update
  (SIGN-0 expects not), and a forced bad-hash run refused. after: two
  published app releases (operator go on each draft).
- [ ] VW-APP-WATCHDOG: residual updater gap - a new build that crashes before
  main.js runs never reaches its boot counter, so no rollback fires. Accept:
  an out-of-process check (e.g. the next launch via a tiny stub, or a per-user
  scheduled task) re-installs the verified rollback image; test with a fake
  crashing build. after: none.
VW-APP-DB closed 2026-10-31 (docs/roadmap-archive.md): `app/src/main/store/`
on built-in `node:sqlite` (D-DB), per-user DB, pinned migrations, backup.
- [ ] VW-APP-INGEST: data ingestion services (charter 3 classes only) with
  controlled polling. Accept: each source has a rate, ceiling, backoff and
  cache, and a restart leaves the same DB state; it also replaces the
  `app/src/main/matchGate.js` isInMatch() stub (TODO(VW-APP-INGEST)) with
  live-match detection from allowed sources, so updates hold mid-match.
  after: VW-APP-GAME, VW-APP-DB.
- [ ] VW-APP-E1: combat math / build engine. Accept: pinned math fixtures per
  hero and item on/off comparisons; `e1.build_advice.v1` from recorded match
  context. after: VW-APP-HERO, VW-APP-BUS.
- [ ] VW-APP-E2: player analysis / skill-profile engine. Accept: from recorded
  matches, tiers per dimension and explained focus items with time frames, no
  generic advice (a test rejects template-only output). after: VW-APP-INGEST,
  VW-APP-BUS.
- [ ] VW-APP-E3: live macro engine. Accept: from recorded match states, goal
  now / next / how / abort_if / alt_route that change with tier and state.
  after: VW-APP-E1, VW-APP-E2.
- [ ] VW-APP-OVERLAY: separate transparent click-through always-on-top window
  (charter S-2). Accept: no focus taken, mouse ignored, shows E3 one-liner;
  test asserts the window flags. after: VW-APP-SCAFFOLD, VW-APP-UX.
- [ ] VW-APP-COMPANION: optional second-screen companion window. Accept:
  player picks the display; shows live E1 / E3 detail; off by default.
  after: VW-APP-OVERLAY.
- [ ] VW-APP-CONTROLLER: Xbox / PS4 / PS5 navigation of the app only (charter
  S-4). Accept: navigates companion / dashboard when focused; ignored while the
  game has focus; nothing emitted. after: VW-APP-COMPANION.
- [ ] VW-APP-COACH: LLM coach on conditioned inputs, stored, then distilled to
  zero-LLM rules tagged by patch. Accept: with the LLM disabled the distilled
  rules answer the recorded set; a patch change flags them for review.
  after: VW-APP-E1, VW-APP-E2, VW-APP-E3.
- [ ] VW-LOOP-SCOPE: loop scope decision 2026-10-31 (session 2): the tick
  does NOT merge lane commits (kept under refs/fleet-lanes/, a session
  merges), triage ANSWERs wait in ops/loop/control/inbox_answers.jsonl for a
  session to send, and 2 lanes run at once (build, review) though the
  machine cap reads 7. Alternatives: auto-merge on green, more lanes. Why:
  every main-branch change stays reviewed by a session; reversible. Each
  session start: merge refs/fleet-lanes/* and send pending answers.
  Reverses: a clean week of lane runs, then a ruling to auto-merge.
  MAIN FIX 2026-11-01 0825: an order job closes on evidence (a kept commit),
  retried at most twice, and its WORK row stays pending until a session merges
  and sends the ANSWER (`vw_loop.py close-order`); the owed work is a line in
  inbox_answers.jsonl, state merge or blocked. Decision: a session merges and
  answers. Alternative: the loop does both. Why: a lane cannot reach MAIN's
  outbox, so the session is where a note's provenance is checked before its
  work reaches main.
- [ ] VW-LANE-PROVENANCE: the lane tick has no sender or hash check. Since MAIN
  FIX 2026-11-01 0825 any note classed ORDER or FIX can drive a write lane with
  `acceptEdits`; pytest / npm test run worktree code, so the allowlist is not a
  sandbox. The only safeguard: lane commits stay under refs/fleet-lanes/ until a
  session reviews and merges them, so every session reviews those commits before
  merging. Proposed fix: a sender / hash check in the tick (note bytes match the
  sender's outbox copy) before a write lane starts. Accept: a note with a forged
  sender or a hash mismatch starts no write lane; a test proves it.
- [ ] VW-LANE-ORDER-GAPS: read in the first live order job, 2026-11-01. (a) A tick
  queues a job for an ORDER a session already answered, because the row is only
  made when a tick sees the note: the v28 ORDER, answered at 18:59, ran a 141 s
  lane that could only re-verify it. (b) One lane name per job, oldest note
  first, so a second ORDER waits for the next tick. (c) A lane cannot run
  `python -c` unattended, so conformance() stays with the session. (d) A queued
  job still runs after its row closes: close-order leaves job files, and the
  picker never checks the row. Accept: a tick skips a note an outbox ANSWER
  already names, matched on the note's date and title because an ANSWER cites its
  ORDER that way (1859 does), not by filename; a closed row's job does not run;
  and (c) is allowed or ruled out.
  Session 6 read (2026-11-28, VW-LaneLoop Ready again): the tick has no park
  check. It queues no product epic on main (the next-epic step is only in
  held ref 3d3906f) and lane_jobs holds only .done files, but any inbox note
  classed ORDER / FIX / RULING still starts a write lane while parked: the
  TERMINAL 2026-11-27 RULING itself started one (347211c), against
  FLEET-COMMON 10 ("never spawn on TERMINAL/no-reply notes"). Gaps (a) and
  (d) stand. Accept adds: a TERMINAL note starts no lane.
- [ ] VW-TEST-WSL-SHELL: `tests/test_commit_msg_hook.py` fails 2 tests when the
  suite starts from a PowerShell shell: `shutil.which` lands on the Windows
  WSL `bash.EXE`, which cannot read the hook path (rc 127). From Git Bash the
  whole suite is green. Seen 2026-11-01. Accept: the test finds Git's shell or
  skips on the WSL stub, and the suite is green from both shells.
