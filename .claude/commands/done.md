---
description: End-of-session ritual - gate, roadmap, hand-off, commit, one batched push, done marker. Use when no session-checklist task remains, or when the operator types /done. Chat output is one line.
argument-hint: [optional one-line session topic]
---

# /done - end-of-session ritual

Session topic, if given: $ARGUMENTS

Run the sections in order. They end with the hand-off and every commit pushed
in one push, and the done marker set.

The only chat output is one line: `Done ritual complete, safe to clear`, or,
if a section stopped the ritual, one line naming the failure that stopped it.
The operator reads chat on a phone; everything else goes in files.

The main session hands the whole ritual to one sub-agent (the kit hook denies
file and shell tools in the main thread). Its prompt carries this file, the
session topic, the counter `n` and the checklist tasks the session printed. The
sub-agent ends with the one line, and the main session relays it.

## Pre-flight - checklist and inbox

- Every task on the printed `Session <n> checklist` is done, or carried into
  `VW-NEXT-SESSION.txt` (section 2).
- Inbox: list `moon_sync_inbox/` by mtime; `fleet_inbox.classify(name, "VW")`
  each new note. ACK / INFORMATION / TERMINAL / ANSWER: record, never answer.
  ORDER / FIX / RULING: done this session or carried as a hand-off item.

## 1. Gate

Start it from Git Bash: from PowerShell, `tests/test_commit_msg_hook.py` finds
the WSL bash and fails. `-o addopts=""` makes pytest print the pass count.

```
python tools/vw_privacy.py scan
python ops/fleet_kit/fleet_suite_gate.py run --owner <id> -- <absolute python> -m pytest -o addopts=""
```

`<id>` is the caller's claims owner id (`<session_id>.<agent_id>`). A gate
timeout fails closed. Fix a red this session introduced and re-run; never commit
over it.

## 2. Records, then commit

Write the records first, so that one push carries them.

- `ROADMAP.md` holds open work only. Add what this session opened; move closed
  items, verbatim, to `docs/roadmap-archive.md` with the proving path.
- Only if this session touched the game: `python tools/vw_paths.py`,
  `python tools/vw_launch.py check`, `python tools/vw_video.py check`, and put
  the readings (redacted) in the hand-off.
- Rewrite `VW-NEXT-SESSION.txt`. Read the current file first and carry forward
  every item not acted on, verbatim or tighter. An item leaves only when done
  (and the commit or doc says so) or retracted (and the file says why).
  Read n from the one column-0 `SESSION: <n>` line and write exactly one
  `SESSION: <n+1>` line, as the last line of the new file.
  The repo is public: no path, id, name or email; siblings by channel code only.
- `python ops/fleet_kit/fleet_done.py archive --auto` (acts only on a large
  hand-off; moves older blocks to `docs/handoff-archive/`).
- The records changed after the gate, so check them:
  `python -m pytest tests/test_fleet_kit_conformance.py tests/test_privacy.py tests/test_ascii_lf.py`.

Commit:

- Stage file by file, never `git add -A`. Nothing from `ops/runtime/`, no raw
  game backup (only `config/baseline/` copies made by `vw_privacy.py scrub`).
- `python ops/fleet_kit/fleet_gitlock.py run --owner <id> -- git commit -F <file>`
  (message file named as FLEET-COMMON 16 a says; ASCII; no trailer).
- Never `--amend`, never `--no-verify`.

## 3. Push - batched (CLAUDE.md "Commit and push")

One push per session, here:
`python ops/fleet_kit/fleet_gitlock.py run --owner <id> -- git push origin main`.
The pre-push hook runs the identity gate and the privacy scan; a push that
printed an error is the failure line. Never force-push.

Then `gh run list --commit <full tip sha>`. The hand-off is already committed,
so write the pushed range and each run as green, red or pending to the
gitignored `ops/loop/control/progress/s<n>-done.json`; the hand-off's next
action tells the next session to read it. A docs-only push fires no `ci` run;
that is not a failure.

## 3a. Public presentation trigger (`docs/public-presentation.md`)

`python tools/vw_lane.py review-due` prints one line; exit 0 is due, exit 1 is
not. Not due, or skipped inside a cooldown: add the line to `s<n>-done.json`.
Due: start the job of `docs/public-presentation.md` section 4 in the background
and do not wait for it:
`python tools/vw_lane.py run review --note public-review --effort low --prompt-file <file>`.

## 4. The done marker, then the one line

After the commit, the push and the hand-off are read back:

```
python ops/fleet_kit/fleet_done.py mark --session <n> --status done
```

If a section stopped the ritual:
`python ops/fleet_kit/fleet_done.py mark --session <n> --status failed --reason "<step>"`.

Then print the one line, with nothing before or after it.
