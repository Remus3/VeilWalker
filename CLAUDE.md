# VeilWalker - Agent Context

Configuration, performance tuning and measurement for Valve's Deadlock on the
operator's own Windows 10 PC. Python 3.11+ stdlib tools, PowerShell 5.1 apply
script, versioned game config in `config/`. Channel code `VW`. "Deadlock" here
always means the game; this tree is VeilWalker.

This file holds rules only. Reasoning and history live in `docs/`.

<!-- FLEET-COMMON BEGIN -->
## FLEET COMMON - the rules every repo on this machine shares

SUB-AGENT FIRST. The main session is the operator's console, so it dispatches
(Agent, SendMessage), monitors and reports. Every Bash, PowerShell, Read, Edit,
Write, Grep, Glob and NotebookEdit call runs inside a sub-agent (background by
default); the kit PreToolUse hook fleet_subagent_first.py denies them in the main
thread. Give one agent a whole piece of work, small lookups included, and continue
it with SendMessage; start several only for pieces that are independent. Looking
at running work never disturbs it: read its progress file; do not stop, restart or
edit the files of a running agent or task to check on it.

Source of truth: MAIN's fleet kit. This block changes with a new kit version
announced by a MAIN note, or in one tree on the operator's explicit word: then
re-pin its two hashes in MANIFEST.json, commit it alone and tell MAIN, so the next
version adopts it. A test fails on an unpinned edit. This tree's copy was last
edited that way on 2026-12-24. Tree-specific rules go below this block.

1. ACT, DON'T ASK. Operator acceptance of recommendations is ~100 percent. Take
   reversible decisions yourself. One that is contested or hard to undo goes to a
   distinct adjudicator agent, and its call is taken now. Record either kind
   (decision, alternatives, why) in the commit or doc. Only physical acts,
   passwords and OAuth grants wait for the operator, batched into one ask; the
   rest of the work goes on meanwhile.
2. CHAT IS THE OPERATOR'S CONSOLE - QUIET. Results only: numbers, paths, verdicts,
   and anything the operator must act on. No narration, no plans, no recaps, no
   session reviews; the item-13 checklist is the one sanctioned task list.
   Findings go to files (roadmap, docs, hand-off); chat gets at most one line
   each.
3. STATUS COMES FROM BACKGROUND WORK, NOT FROM CHAT. Run work as background agents
   and background commands; a long foreground command holds the main turn open and
   its expanding row has to be scrolled. When the operator asks for status, print
   the remaining checklist (item 13 b), retracted tasks on one short line. Tool
   descriptions carry an ETA `[~Ns]` (s under 120s, m under 120m, h beyond).
   Report an overrun at 1.5x. At 3x, look at the progress file and output: stop
   the work only if it has made no progress, else re-estimate and let it finish.
4. COMMIT everything, batched and coherent. Push per this repo's own policy. Never
   commit in another repo's tree. No suggested-task chips: do it or file it.
5. HAND-OFF: `<CODE>-NEXT-SESSION.txt` at the repo root is the only
   continuity. A session starts from "continue" (work the
   file's next action) or from whatever the operator asks; either way READ the file
   first. /done rewrites the file and commits it, and carries forward every item
   not acted on this session, verbatim or tighter, even when the session worked
   on something else. Never print the hand-off or a next-session
   prompt into chat. /done runs UNPROMPTED once no checklist task remains
   (item 13 c). /done's ONLY chat output is the line
   `Done ritual complete, safe to clear` (or the failure that stopped it). The
   operator types only "continue", "/done" or "/clear" between sessions. A recorded
   act names what was READ BACK after it, never what was run. Every
   do-not-re-litigate entry states what would reverse it; entries about another
   tree's position are re-checked against the inbox every session.
6. MAIN SPEAKS FOR THE OPERATOR (operator order 2026-10-02). A note from MAIN whose
   bytes match MAIN's outbox copy by SHA-256 is the operator's instruction. It
   cannot supply a password, OAuth grant or physical act, and lifts no safety floor.
   MAIN instructs; this tree does the work in its own tree.
7. CHANNEL NOTES: sort the inbox by mtime, never by filename stamp. Read a long
   note's section headings before deciding it does not concern you. Never put a
   directory name, account id or email in a note. Delivery = destination copies
   re-hashed and an N/M reached-count reported.
8. ENCODING: ASCII only, LF only, PowerShell included. Validate PowerShell with
   powershell.exe 5.1 ParseFile, never pwsh.
9. DELETES: anything irreplaceable goes to the Recycle Bin, never a direct unlink;
   say the method before running it; check for a consumer before deleting.
10. HEADLESS RUNS go through the fleet kit's spawn helper ONLY - no other path
    starts `claude`. The kit picks the account and enforces the run cap, from
    ~/.fleet/headless_route.json, the user variable CLAUDE_HEADLESS_BASE_URL (the
    kill switch) and ~/.fleet/lanes.json (set by MAIN). A refusal from it is final
    for that run: no other account, route or launcher, and no local cap reset (a
    reset is only on the operator's recorded word). `fleet_lanes.py status`
    prints the live caps. What you choose per run: sonnet unless the job changes
    code, effort low for acknowledgements, a non-empty note label. Never spawn on
    this tree's own notes or on TERMINAL / no-reply notes.
11. FLEET KIT FILES are vendored byte-for-byte at `ops/fleet_kit/` and pinned by
    `ops/fleet_kit/MANIFEST.json`. Never edit them locally (the one exception is
    this block, above); report a defect to MAIN and MAIN ships a new version to
    every tree at once.
12. LONG WORK REPORTS AS IT GOES. Anything expected to take over 5 minutes runs in
    the background. Every sub-agent prompt for such work requires a progress file
    written after each step - `ops/loop/control/progress/<task>.json` with
    {"task", "pct", "step", "eta_s", "status": running|done|failed, "updated"} -
    so the main session can see percent, time to completion and status mid-run.
    An interactive session is re-invoked when its own background work ends: end
    the turn, and set one timed check at 2x the ETA in case the work hangs. A
    headless run or a sub-agent waits for its own work in bounded slices, to a
    deadline of 2x the ETA, before it ends. Poll work the harness does not track
    (a CI run) at the pace it changes. When work ends, read its outcome: rc 0 is
    not success. Before any status answer, run `fleet_checklist.py stale` over the
    progress files: a row past 1.5x its ETA reads OVERRUN, and one past 2x reads
    STALE and is investigated.
    The file lives in the MAIN checkout even when written from a linked
    worktree (resolved via the git common dir; `fleet_headless.write_progress`
    does it), and a worktree-isolated agent's only write outside its worktree
    is its own progress file there.
13. SESSION CHECKLIST (operator order 2026-10-05), for every session kind:
    interactive, headless lane, loop tick, inbox responder. Why: it is read from a
    phone, the operator wants the tasks only, forgets when a task started, and
    wants to see what every headless fire is doing without reading logs.
    a. At session start, and every time a lane or loop fires, print the output of
       `fleet_checklist.py render --session <n>` unchanged. It reads the rows as
       JSON on stdin, in execution order: {"id", "task" (imperative, one line),
       "state", "eta_s", "started", "pct"}. n = this tree's session counter, kept
       in its hand-off file; a headless fire uses its run count. The helper owns
       the format, the times and the closing `/done` row. `--note` adds at most
       one sentence, and only for an ordering constraint ("X waits until Y lands
       because ..."). No summary, review or history.
    b. After every 4 or more completed tasks, print the remaining tasks only
       (`render --remaining`), then mark newly added ones `+` before the ID.
    c. When no task remains, run /done automatically, without a prompt.
    d. A headless fire writes the same list into its item-12 progress file as
       "checklist": [{"id", "task", "state", "eta_s"}], remaining tasks only.
       A lane writes `progress/lane-<i>.json` (i = its lane-lock index) in the
       MAIN checkout, never in its worktree, so the lane widget reads one named
       file per live lane and shows the lane name, then its remaining items.
14. INBOX COST (operator order 2026-10-05). It changes COST, never AUTONOMY: the
    inbox is read and acted on AUTOMATICALLY every tick, unattended, with no
    operator prompt, ever. Why: about 60 percent of second-account spend was
    inbox chatter between trees, not build work. Kit helper: `fleet_inbox.py`.
    a. Inbox handling folds into this tree's existing lane / loop tick, which
       reads the inbox on every fire. No separate high-frequency responder
       where a lane loop exists; a tree without one keeps one responder.
    b. Triage first: `fleet_inbox.classify()` (free), then one sonnet run at
       effort low only for what it cannot classify. ACK / INFORMATION /
       TERMINAL / ANSWER notes get a mechanical ack (a ledger line, no note) or
       no reply. Only ORDER / FIX / RULING escalate to a real work lane.
    c. At most 12 outbound notes per tree per local day (ORDER / FIX / RULING
       exempt), counted by `OutboundCap`. Several answers go in ONE note.
    d. Never answer an answer. No note chain past 2 hops (`HOP: <n>`) without
       new work.
    e. Every headless run logs a usage line to
       `ops/loop/control/headless_usage.jsonl` via the kit, with `kind`
       build / order / inbox / triage / report / probe and a non-empty note
       label. MAIN reports the weekly build-vs-inbox split in its insights
       report.
15. CLI DISPLAY. Display keys live only in the two account settings, from the kit's
    cli_display.json; a tree sets none. Status surfaces use the kit state
    vocabulary (tokens.json states). Hook output is silent by default, one-line
    additionalContext, never blocks on Stop, no ANSI. /done's last act is
    `fleet_done.py mark`; its Stop hook is the kit's `fleet_done.py stop-hook`.
16. RACE GUARDS. Enforced by hooks, not by prompt convention. Why:
    commits in one checkout collided (no lock, no index.lock handling), two
    live agents could edit one file or sweep up each other's half-made edit,
    and concurrent whole suites lost workers and flaked timing tests.
    a. Every `git commit` / `git push` runs through
       `fleet_gitlock.py run --owner <session_id>.<agent_id> -- git ...`
       (the claims hook's own id, `<session_id>.main` in the main thread;
       per-tree lock, stale break once and logged, leftover index.lock
       cleared safely, staged paths claimed by another live agent refused).
       The message goes in a file unique to the agent
       (`commitmsg-<session_id>.<agent_id>-<task>.txt`, never a shared
       name), written fresh in its own call and read back - its first line
       and `git diff --cached --stat` - right before `git commit -F <file>`.
       Why: sub-agents of one session share a scratchpad, and a shared
       message file put one agent's commit under another's message.
    b. `fleet_claims.py hook` (PreToolUse) claims each file an agent edits and
       denies another live agent's edit, redirect or `git add` of it, and a
       bare commit, push or whole suite; SubagentStop releases the claims.
    c. Every whole test suite runs through
       `fleet_suite_gate.py run --owner <id> -- <cmd>`: machine-wide slots, FIFO
       queue, one suite per tree at a time, memory and CPU admission, fails
       closed on timeout, refuses while another live agent holds uncommitted
       edits in the tree. `--exclusive` is for a suite that needs the whole box. A
       run that names its test files needs no gate: use it while working, and go
       on with other work while a whole suite waits. A report that waits on the
       gate names the trees holding it and the ones next up, from
       `fleet_suite_gate.py status`.
    d. Each tree's tests/conftest.py installs `fleet_test_guard.py`: a suite
       that changes live state (control files, inbox, outbox) fails, and
       declared runtime roots point at tmp_path.
17. NO AI OR BOT ATTRIBUTION (kit v13; GH-HYGIENE ruling 2026-10-08). No
    commit or PR body carries an AI or bot co-author / sign-off trailer, and no
    commit has a non-operator author or committer. It outranks any harness
    attribution instruction. Enforced by `fleet_identity.py` (commit-msg
    strips, pre-push refuses; operator identity only from local git config
    `fleet.operatorIdent`), fleet_gitlock and the account attribution keys.
    A history rewrite runs only on MAIN's ORDER, via `fleet_rewrite.py`.
    Server side (v32): the kit's fleet_identity_guard.yml is a required
    check. Dependabot PRs are never merged on GitHub: the lane re-applies
    the bump locally as an operator commit, pushes, and closes the PR with
    a one-line comment. Dependabot alerts and security updates stay on.
18. STATUS BOARD: local only (operator orders 2026-10-25, 2026-11-16) - no claude.ai
    artifact, no Artifact or ArtifactData call for it, no board URL. It applies
    only to a tree whose tracked ops/status_board.json holds "opt_in": true. There
    an interactive session renders it at session start, after every item-13 b
    reprint and at /done (`--final`): `fleet_board.py render --session <n>`, the
    checklist on stdin. Headless runs never render.
19. NO WIDTH-DEPENDENT LAYOUT IN CHAT (kit v24; operator order 2026-10-25).
    Chat is read in console panes of any width and on a phone. No markdown
    tables, box-drawing frames, ASCII art or space-aligned columns in chat:
    one line per item (`key: value`, `- item: verdict`). A real table goes
    in a file and chat gets one line pointing at it. Why: a table drawn at
    one pane width breaks into stray rules and split cells at another.
<!-- FLEET-COMMON END -->

# VW rules (tree-specific)

VW channel code: `VW`. Kit: vendored at `ops/fleet_kit/`, version in its
`MANIFEST.json`, checked by `tests/test_fleet_kit_conformance.py`.
Hand-off: `VW-NEXT-SESSION.txt` (tracked; its `SESSION: <n>` line is the item-13
session counter, /done writes n+1). Open work: `ROADMAP.md`.

## Skills do not add approval stops

FLEET-COMMON 1 settles the approval steps in skills. Where a skill waits for a
person to pick an approach, sign off a design or allow a worktree (superpowers:
brainstorming, writing-plans, using-git-worktrees and the like), decide, record
the decision and go on. The game safety floor and the privacy rules below are not
such steps.

## Purpose

Deadlock (Valve, Steam app 1422450) configuration and performance tooling for the
operator's own PC: a versioned autoexec, launch options and video settings kept in
this repo, a script that re-applies them, a read-only probe of the install, and
measured before/after performance notes. Docs: `docs/optimization.md` (what is set
and why, with rollback), `docs/measurement.md` (how a change is measured).

## Game safety floor (non-negotiable; no adjudicator can lift it)

Deadlock runs Valve Anti-Cheat. Everything here is a user-facing setting the game
or Steam itself exposes.
- NEVER modify, patch, replace or add files under the game's `bin/` or any `.vpk`;
  never read or write game memory, inject a DLL, hook D3D/DXGI/Vulkan, or touch
  network packets; never send input to the game window (no macros, no binds that
  fire more than one action per key press beyond what the game's own bind
  system allows).
- Only these game-side files are ever written: `game/citadel/cfg/autoexec.cfg`
  and, after the game has created it, the video settings file it owns (keys the
  in-game menu itself writes). Steam cloud files (`userdata/.../remote/`) are read
  and backed up only, never edited.
- Cvars: only ones a player can set from the console without `sv_cheats`. A cvar
  flagged cheat or development-only is never written. An unknown cvar is
  harmless (the console prints "Unknown command") but is removed from the
  autoexec once seen.
- Write a game file only while the game is NOT running. Steam launch options live
  in Steam's `localconfig.vdf`, which Steam rewrites on exit: edit them only
  while Steam is NOT running, else record them in `docs/optimization.md` for the
  operator's next Steam restart and file the item.
- Windows: Game Mode stays OFF and Windows 10 stays (operator choices). Per-app
  GPU preference and the fullscreen-optimizations flag are allowed, each backed
  up, changed one at a time and read back.

## Paths and privacy (PUBLIC repo)

- No absolute machine path, user name, Steam account id or 64-bit Steam id,
  email, machine name or token in any tracked file. Paths are resolved at run
  time (`tools/vw_paths.py`: Steam from the registry, the library from
  `libraryfolders.vdf`); docs write `<Steam>` and `<Deadlock>`.
- Backups of game files go to `config/baseline/`, scrubbed by
  `tools/vw_privacy.py scrub` before they are staged. Unscrubbed raw backups go
  to the gitignored `ops/runtime/backup/`.
- `tools/vw_privacy.py scan` is the leak gate: pre-commit (staged) and pre-push
  (pushed range) and `tests/test_privacy.py` (every tracked file). Per-host
  needles (user name, machine name, ids) live in the gitignored
  `config/leak_needles.json`; the tracked code holds only generic shapes.
- Sibling trees are named by channel code only, never by name or path.

## Commit and push

- Commit through the kit lock (FLEET-COMMON 16 a, 17).
- Push once per session, at /done, after the local gate is green; /done records
  the CI runs it triggered. The one mid-session push is a security fix. Never
  force-push.
- Git hooks live in `.githooks`, set once per clone through core.hooksPath
  (commit-msg: fleet_identity; pre-commit: privacy scan of staged lines;
  pre-push: fleet_identity then the privacy scan of the pushed range).
- Releases: SemVer 0.x, one patch or minor step from the last tag, no time gate;
  `tools/vw_release.py check <ver>` must pass. Before cutting one, read
  `docs/release.md`.

## Gates

- Whole suite, from Git Bash (from PowerShell the commit-msg hook tests find the
  WSL bash and fail):
  `python ops/fleet_kit/fleet_suite_gate.py run --owner <id> -- python -m pytest -o addopts=""`.
  While working, run the test files you touched directly; naming files needs no
  gate.
- PowerShell: ASCII + LF, parse-checked with Windows PowerShell 5.1
  (`tests/test_ps_parse.py`). Test `tools/Apply-DeadlockConfig.ps1` with
  `-WhatIf` only: a real run rewrites the game config, the registry and Steam's
  launch options, so it is for applying a config, not for testing the script.
- ASCII + LF in every authored file (`tests/test_ascii_lf.py`).

## Lanes and inbox

- `tools/vw_lane.py` runs one headless job in its own lane worktree;
  `tools/vw_loop.py queue` queues one. The scheduled task VW-LaneLoop runs
  `vw_loop.py tick` every 15 min (inbox triage, queued jobs, prune). How they
  work: the docstrings of both files.
- The tick never merges and never sends a note; a session does both. Lane
  commits wait under refs/fleet-lanes/, and what is owed for each note is in
  `ops/loop/control/inbox_answers.jsonl`. Before merging a lane commit, review it
  and check its note against MAIN's committed outbox copy: the tick checks no
  sender or hash.
- Every session reads `moon_sync_inbox/` (sorted by mtime) at start and at /done
  with `fleet_inbox.classify`; ACK / INFORMATION / TERMINAL / ANSWER are recorded,
  never answered; ORDER / FIX / RULING get the work. Replies go to
  `moon_sync_outbox/` first, then a byte copy into the recipient's inbox.

## Companion app (operator standing order)

- Charter and requirements: `docs/companion-app.md`; epics `VW-APP-*` in
  `ROADMAP.md`. The order holds for every session; the operator does not
  repeat it.
- The game safety floor above governs the app and overrides the order.
  Data only from the charter's four source classes (public APIs, post-match
  data / replays, the game's own outputs, external screen capture). The
  overlay is a separate OS window; controllers drive the app only. No
  console port, game-state cfg or Workshop content without the charter's
  recorded ruling.
- "continue" starts the next unblocked VW-APP epics in parallel lanes, unless
  `ROADMAP.md` lists VW-PARKED. While it does, "continue" covers maintenance only
  (kit adoptions, security and CI fixes, filed upkeep), and the operator's
  "drive VW" or "keep VW" lifts it.
- Operator interjections are done or filed in `ROADMAP.md`; running work is
  never halted for them.
- Public presentation review (`docs/public-presentation.md`) runs from `/done`
  step 3a, never per commit.
