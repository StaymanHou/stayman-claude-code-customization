---
stage: design-priors
state: in-progress
updated: 2026-12-13
---

# Design Priors — my-claude-code-customization

<!-- Schema: workflow-system/product/arch.md → "File Schema: Design Priors Format".
     This repo's OWN dogfood priors (operator decision 2026-11-04). It is state for this repo's planning
     skills, not a shipped default for consuming projects. -->

## P-LIVE-SETTING — live host setting vs. recorded snapshot
- **axis:** when the environment reports an operator setting live (e.g. Claudesk's per-workspace drive mode) and the workflow also holds a recorded value (handoff pointer, WIP field), which one governs
- **lean:** the live setting governs; recorded copies defer to it (e.g. `drive_mode: from-claudesk`) instead of competing. Does not override an explicit in-conversation instruction, a tour run's pinned mode, or the incident Mode-2 rule.
- **inferred-why:** the operator changes the live setting deliberately and at any time; a recorded value is a snapshot from an earlier moment, so obeying it silently overrides the operator's latest intent
- **date:** 2026-11-04 (decided 2026-11-03 at drive-mode-picker-select-ui P1.verify-human.2 + the handoff-marker extension; operator confirmed the inferred-why)

## P-ONE-WORD-CONVENTIONS — what the operator must say vs. what the agent infers
- **axis:** when designing an operator-facing convention (a command word, drive-mode cue, handoff or away phrase), how much the operator must spell out vs. how much the agent infers
- **lean:** one word carries the full meaning; the agent infers the rest from context and the project's `CLAUDE.md`, and asks only what it truly cannot infer — never a questionnaire. Governs the *operator-utterance* side of a convention only (not error-message tone, not option counts).
- **inferred-why:** these words get used at the moments an extra turn costs most — leaving, dictating, busy elsewhere — so a convention that makes the operator explain themselves has failed at its job
- **date:** 2026-12-13 (decided while designing the AFK convention: the operator replaced a proposal with a liveness question, gate pre-clearing and pre-departure Q&A with "I just say I'm going AFK, without having to explain anything else"; operator confirmed the inferred-why)
