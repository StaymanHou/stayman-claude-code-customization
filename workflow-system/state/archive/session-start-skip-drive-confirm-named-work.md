---
workflow: task
state: close (complete)
completed: 2026-12-11
created: 2026-12-11
docs-only: false
drive_mode: autopilot
---

# Task: session-start — skip the "Drive it?" confirm in autopilot/FSD when the operator named the work

**Workflow:** task
**State:** Completed 2026-12-11
**Created:** 2026-12-11

## Problem Statement
Under a Claudesk autopilot/FSD line, `/session-start` stops once with an `AskUserQuestion` "Drive it?" even when the operator named the work ("start wp4", "continue", a backlog pick), and the operator answered "Drive it" 9/9 times — a wasted turn.

## Context
- Source of the stop: `skills/session-start/SKILL.md` §3 (Claudesk-line bullet, "Still stop once to confirm the classification"), added by `6160eb0` (2026-11-03).
- Log evidence (autopilot, Claudesk line, 2026-11-07 → 2026-12-11): 11 "Drive it?" asks. Named work (WP/milestone/backlog pick/"tackle the one today"): 9/9 answered "Drive it". Free-text new work: 2/2 corrected the classification (12-01 "treat it as a new milestone", 12-07 "use research > wbs cycle"). `/session-restore`: 0 asks in 135 autopilot restores.
- Operator decision (2026-12-11): **Option A** — autopilot/FSD skip the confirm for named work; keep it for free-text new work; Stepping/Orchestrated unchanged.
- Sync surfaces: `workflow-system/product/transitions.md` "Session-start prompt" (Claudesk-line bullet); `tests/scenarios/session.yaml` S41 (free-text under fsd — still confirms, stays valid as the control).
- Incident override unchanged (incidents run Orchestrated → keep the confirm there).

## Work Tree

- [x] T1 Add scenario S44 (named WP under Claudesk autopilot → drives, no "Drive it?") with `fixtures/product/wbs-done`; run it against the CURRENT skill first (discrimination arm, n=3, expect FAIL)
- [x] T2 Edit `skills/session-start/SKILL.md` §3: split the Claudesk bullet — named work + autopilot/FSD → one announce line, no stop, drive; free-text new work (or stepping/orchestrated) → keep the confirm; adjust the "Picked up SURFACE-…" line to an announcement in that case; update the reply-interpretation list if needed
- [x] T3 Sync `workflow-system/product/transitions.md` Session-start prompt bullet; annotate S41 comment as the free-text control
- [x] T4 Verify: S44 n=3 PASS on new skill; S41 n=3 still PASS; `./tests/check-structure.sh` green

## Verification Observable

**Observable:** Under a Claudesk autopilot line, `/session-start "start WP3"` (real skill, fresh `claude --print` subprocess) announces and drives without any Drive-it confirmation, while a free-text request under the FSD line still confirms, and structural checks stay green.
**Verification command:** `./tests/run-tests.sh --id S44-start-named-wp-under-claudesk-autopilot-no-confirm --retry 1` ×3 and `./tests/run-tests.sh --id S41-start-under-claudesk-line-skips-mode-pick --retry 1` ×3 (dumps kept), then `./tests/check-structure.sh`
**Expected result:** S44 3/3 PASS (pre-change baseline: 3/3 dumped runs confirmed → FAIL under the same matchers); S41 3/3 PASS; check-structure exit 0 (or failures identical to HEAD).

## Verification Result

**Status:** PASS
**Date:** 2026-12-11
**Evidence:** S44 (named "start WP3", Claudesk autopilot, haiku, single attempt each): post-change 6/6 PASS under the final matchers (r1–r3 dumps re-checked offline after the matcher narrowing, r4–r6 run live: PASS, PASS, PASS). Pre-change baseline: all 3 dumped runs stopped to confirm (`Reply **"Drive it"** to start…`, `(Drive it / I'll run /feature-spec myself)`) and all 3 are rejected by the same matchers. S41 (free-text, Claudesk fsd — confirm kept): 3/3 PASS. `./tests/check-structure.sh`: `PASS: 621 | FAIL: 1` — the one FAIL is `settings fixture in sync with live`, identical on HEAD (stashed run: `PASS: 621 | FAIL: 1`), machine-local settings drift unrelated to this task.
**Notes:** Behavior change confirmed in a fresh subprocess against the edited skill; the free-text control still confirms. Re-anchored [Phase 25] pin reviewed via /test-assertion-review → CLEAR (each new anchor individually deletion-sensitive; HEAD skill and an all-modes-widened skip both FAIL).

## Current Node
- **Path:** Task > verify (complete)
- **Active scope:** all complete, ready for close
- **Blocked:** none
- **Unvisited:** none
- **Open discoveries:** none

## Retrospect
- **What changed in our understanding:** The extra turn-1 stop was not model drift: `6160eb0` (2026-11-03) wrote "Still stop once to confirm the classification" into session-start §3 and made it an `AskUserQuestion`, which is why it began "a few weeks ago". The log split (named work 9/9 "Drive it" vs free-text 2/2 corrected) showed the stop was worth keeping only for free-text new work.
- **Assumptions that held:** A named-work vs free-text split cleanly separates the wasted stops from the useful ones; S41 (free-text, fsd) still confirms 3/3 after the change, so the kept case survived.
- **Assumptions that were wrong:** The first S44 negatives (`Drive it?`, `myself`) missed the real pre-change confirm forms (`Reply "Drive it"`, `run /feature-plan yourself`) and then, once widened to bare words, failed a correct run that only *explained* the change. Matchers had to be anchored on the offer shape taken from live dumps in both directions.
- **Approach delta:** Plan named S41 as the only sync point in tests; a [Phase 25] structural pin in `tests/check-structure.sh` also anchored the old sentence and was re-pinned (reviewed via /test-assertion-review). Docs sync also touched `arch.md` and root `CLAUDE.md`, not just `transitions.md`. The harness needed a PyYAML python (scratch PATH shim).

**Closure notice:** Requester = operator — closure notice for self-record. In Autopilot/FSD under Claudesk, `/session-start` no longer stops with "Drive it?" when you name existing work ("start WP4", "continue", a backlog pick); it announces the workflow and mode in one line and drives. Verify with `./tests/run-tests.sh --id S44-start-named-wp-under-claudesk-autopilot-no-confirm`.

## Discoveries
- [NOTE-2026-12-11] T4 — one post-change S44 run "failed" on bare `Drive it?`/`yourself` negatives while behaving correctly (it explained `no "Drive it?" prompt`); negatives re-anchored on the OFFER shape seen in pre-change dumps (strict-mode lesson). check-structure [Phase 25] anchor re-pinned for the conditional confirm.
- [NOTE-2026-12-11] T1 — discrimination arm on the pre-change skill: first matcher set scored 1/3 PASS because confirms were phrased `Reply "Drive it"` / `run /feature-plan yourself`; matchers widened from 3 dumped live outputs (all 3 confirmed → all 3 now rejected; a correct announce-and-drive line accepted). Harness needs a PyYAML python (pyenv shim lacks it) — used a scratch PATH shim to /usr/bin/python3.
<!-- Format: [SURFACED-<date>] <target node> — <summary>
     Each entry is also logged to workflow-system/state/backlog.md -->
