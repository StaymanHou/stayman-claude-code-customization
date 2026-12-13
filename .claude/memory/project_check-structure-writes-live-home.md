---
name: check-structure-writes-live-home
description: check-structure.sh Phase 4 runs the real install.sh against the real $HOME — never run it on a stashed/older tree (it overwrites the live global snippet)
metadata:
  type: project
---

`./tests/check-structure.sh` Phase 4 runs the real `./install.sh` with the real `$HOME`, twice. Every run therefore re-injects *the checked-out tree's* `CLAUDE.snippet.md` into the live `~/.claude/CLAUDE.md` and re-points the skill symlinks. Every session on the machine reads both.

**Why:** live 2026-12-13 (afk-convention task). A baseline A/B run with the change `git stash`ed silently reverted the global snippet to the pre-change text. It was caught only because task-verify diffed the installed block against the source instead of trusting an earlier grep. Tracked as `SURFACE-2026-12-13-CHECK-STRUCTURE-PHASE4-WRITES-LIVE-HOME` (fix: run Phase 4 under `env HOME="$(mktemp -d)"`).

**How to apply:** until that SURFACE is fixed, don't run the suite on a stashed, older or other-branch tree. If a baseline comparison is unavoidable, re-run `./install.sh` from the current tree right afterwards. Then diff the managed block (between `<!-- BEGIN claude-workflow-system -->` and `<!-- END … -->`, minus its first comment line) against `CLAUDE.snippet.md`. Delete this memory once the SURFACE closes. Related: [[reference_session-log-mining-gotchas]].
