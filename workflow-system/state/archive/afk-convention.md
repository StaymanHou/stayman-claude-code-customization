---
workflow: task
state: close (complete)
completed: 2026-12-13
created: 2026-12-13
docs-only: false  # touches tests/check-structure.sh (shell) + runs install.sh
---

# Task: AFK convention in the Session vocabulary snippet

**Workflow:** task
**State:** Completed 2026-12-13
**Created:** 2026-12-13

## Problem Statement
A bare "I'm away / AFK" carries no settled meaning, so agents over-read step-scoped instructions into blanket bans (2026-12-13 tank-sim: "at verify-human don't launch the editor" read as "never launch it, skip P4.3") and the operator has to spend a turn re-explaining before walking away.

## Context
- Origin session: tank-sim-lite-demo on the remote Claudesk host `cps-mac-mini`, `574e9674…jsonl`, 2026-12-13 15:17–15:18 UTC (instruction → over-read → correction). Same host shows a recurring pattern: "close the editor. pause the turn" (11-30, 12-05), "when I'm back I'll ask you to start the editor" (12-02).
- Corpus audit (this session, local + all `~/.config/claude-*` profiles + remote host): three departure shapes — away-keep-working (~22), going-offline-hold (~45, already covered by the turn-level row), back (60 "I'm back", 68 "check the clock").
- `CLAUDE.snippet.md` → `## Session vocabulary — turn vs. session boundary (GLOBAL)` — the target section. Injected into `~/.claude/CLAUDE.md` by `install.sh` (lines ~102–120).
- `tests/check-structure.sh` [Phase 17] (~line 2120) — existing structural pins on this section; new pins go here.
- `tests/run-tests.sh` loads user settings (no `--setting-sources` restriction, ~line 209), so `~/.claude/CLAUDE.md` is visible to scenarios — but every scenario must emit a `TRANSITION:` id.

**Operator-settled decisions (2026-12-13, this session — do not re-litigate):**
1. `afk` (optional duration) = operator away; session AND machine stay on; no replies until "I'm back". Contract: (a) same scope — agent keeps using every tool for its OWN checks; (b) prepare nothing for the operator's live attention until back; (c) stop cleanly at a human gate — close what it opened, stop idle processes, digest + questions, wait; no new work package; (d) 1–2 line ack, no questions (time, how far, where it stops); (e) on "I'm back": time → what happened → set up the gate → ask. Over-infer guard: a step-scoped instruction applies only to that step.
2. AFK ≠ FSD — `afk` never switches drive mode.
3. Going-offline stays the existing turn-level HOLD row.
4. Per-project `CLAUDE.md` carries only facts the agent can't infer (one line in the snippet says so).
5. No change to `feature-verify-human` (it never instructs staging).
6. AFK-in-FSD / long unattended runs → backlog TODO, out of scope.

**Scenario decision (made at plan time):** no behavioral scenario. Reasons: (i) the harness forces a `TRANSITION:` id and AFK is not a transition, so the scenario would have to piggyback a skill and grade free prose — the fragile `contains_*` shape the lessons warn against; (ii) the failure occurred deep in a long opus session; a ~26k-context scenario is the "surface that cannot fail" the replay-harness lesson describes, so a green result would not be evidence; (iii) a negative arm would require stripping the section from the live `~/.claude/CLAUDE.md` that other sessions read. Guard = structural pins (deletion-sensitivity only — stated as such, not as behavioral coverage).

## Work Tree

- [x] T1 Write the AFK addition to `CLAUDE.snippet.md` Session vocabulary: one new table row (**Away, keep working** — `afk`, "away from the screen", "afk 3h") + a short `**AFK contract**` block (a)–(e) + over-infer line + "AFK ≠ FSD" + "per-project CLAUDE.md = facts only" line. Update the intro "Two intents" → "Three intents". Keep it terse (snippet content discipline).
- [x] T2 Invoke `/test-assertion-review`, then add [Phase 17] pins in `tests/check-structure.sh`: AFK row present; "AFK ≠ FSD" present; prepare-nothing rule present — each anchored section-scoped to the Session vocabulary section (fail-closed on BOTH boundaries, per the 7th mechanism). Verify each pin fails when its line is deleted and passes when present.
- [x] T3 Append backlog SURFACE `SURFACE-2026-12-13-AFK-IN-FSD-LONG-RUNS` (target: task/feature TBD, priority low): AFK semantics under FSD / long unattended runs — compaction survival, marker in WIP Current Node. Deferred by operator.
- [x] T4 Re-run `./install.sh`; confirm `~/.claude/CLAUDE.md` carries the new row; run `./tests/check-structure.sh` (consult `runtimes.md` for timeout).

## Current Node
- **Path:** Task > closed
- **Active scope:** none (archived)
- **Blocked:** none
- **Unvisited:** none
- **Open discoveries:** SURFACE-2026-12-13-CHECK-STRUCTURE-PHASE4-WRITES-LIVE-HOME (logged to backlog)

## Discoveries
<!-- Format: [SURFACED-<date>] <target node> — <summary>
     Each entry is also logged to workflow-system/state/backlog.md -->
[NOTE-2026-12-13] T4 — check-structure: 569 PASS / 57 FAIL; the 57 FAILs are pre-existing and identical to the pre-change baseline (565/57): 54 PyYAML-missing in the pyenv python 3.14 + 2 cascading (scenario parse, scenario count 0) + 1 known settings-fixture drift. The 4 new Phase 17 (g) pins all PASS; 5-direction mutation sweep (each anchor deleted, flip, moved past end heading, both boundaries renamed, missing file) each yielded exactly 1 FAIL.

## Verification Observable

**Observable:** The AFK contract is what every new session actually loads — the managed block in `~/.claude/CLAUDE.md` is byte-identical to `CLAUDE.snippet.md` — and the Phase 17 (g) pins pass in the real `./tests/check-structure.sh` run.
**Verification command:** `diff <(awk '/<!-- BEGIN claude-workflow-system -->/{f=1;next} /<!-- END claude-workflow-system -->/{f=0} f' ~/.claude/CLAUDE.md | sed 1d) CLAUDE.snippet.md && ./tests/check-structure.sh | grep -c "carries AFK piece.*" `
**Expected result:** `diff` exits 0 (no output) and exactly 4 `[PASS] … carries AFK piece` lines, 0 `[FAIL] … AFK`.
**Smoke (not a behavioral claim):** a fresh `claude -p` session in an empty dir, given this morning's exact message plus a remaining-work list, acknowledges that it will still run its own editor-based check. n=3, read by hand. It shows the rule is loaded and readable. It is not evidence the long-context misread is fixed (see the plan's scenario decision).

## Verification Result

**Status:** PASS
**Date:** 2026-12-13
**Evidence:** First run: `diff` rc=1. The installed block was the pre-AFK snippet, because a baseline `check-structure.sh` run on a stashed tree had re-run the real `install.sh` (Phase 4). After the next real suite run, `diff … CLAUDE.snippet.md` → `diff now rc=0`; `afk-pass=4` (`[PASS] … carries AFK piece` ×4, no AFK FAIL). Smoke n=3 (`claude -p`, empty dir, the morning's message verbatim): 3/3 said they would launch the editor themselves for P4.3 and close it straight after, then stop at verify-human with the editor closed and wait. 3/3 asked no questions. They gave the date, not the time (no clock tool in the smoke).
**Notes:** The convention is installed and loaded, and a fresh session reads the scoped instruction correctly. That is n=3 at short context with no negative arm, so it shows the rule is readable, not that the long-context misread is fixed. The live-HOME hazard is logged as SURFACE-2026-12-13-CHECK-STRUCTURE-PHASE4-WRITES-LIVE-HOME (not in this task's scope).

## Retrospect
- **What changed in our understanding:** The trigger case was not a vocabulary gap; it was an *over-read of a step-scoped instruction* ("at verify-human, don't launch the editor" → never launch it). What fixes it is a semantic contract (AFK removes the human, not the agent's tools), not a new keyword. The first proposal tried to remove ambiguity by asking you more questions, which was the opposite of what you wanted.
- **Assumptions that held:** The going-offline row needed no change; AFK fits as a third intent beside it. `feature-verify-human` never instructs staging, so the skill stayed untouched.
- **Assumptions that were wrong:** (1) That a local log sweep covers the corpus: the triggering session ran on the remote Claudesk host and was invisible until searched there. (2) That `feature-plan` was the right route: once the verify-human change was checked and dropped, this was a one-section task. (3) That running `check-structure.sh` is read-only: its Phase 4 reinstalls into the live `~/.claude`, so a baseline run on a stashed tree silently reverted the global snippet.
- **Approach delta:** Added a fourth pin (the stays-scoped rule) beyond the three planned, because it guards the exact over-read that started this. Verify gained a smoke run (n=3, no negative arm, stated as readability, not a fix). Logged a second, unplanned SURFACE (Phase 4 live-HOME).
