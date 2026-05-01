# Session Log: 2026-05-01 — Codex Substantive Intro Review + Overleaf Prep

**Status:** IN PROGRESS

## Objective

Two threads this session: (1) Codex substantive review of the Introduction draft (concepts, framing, contributions, plan of analysis — not writing); (2) prepare the repo for upload to Overleaf via Brett's existing GitHub-Overleaf integration.

## Changes Made

| File | Change | Reason |
|------|--------|--------|
| `Bibliography_base.bib` → `paper/Bibliography_base.bib` | `git mv` | Brett wants a single Overleaf-ready folder; bib next to paper means Overleaf auto-resolves the bib without path gymnastics |
| `paper/paper.tex` | `\bibliography{../Bibliography_base}` → `\bibliography{Bibliography_base}` | Match new bib location |

## Design Decisions

| Decision | Alternatives Considered | Rationale |
|----------|------------------------|-----------|
| GitHub-import to Overleaf, not zip upload | Build flat zip; preserve repo structure with manual main-file selection | Brett's GitHub-Overleaf integration makes the repo state itself the deployment artifact — no bundling step needed |
| Move bib into `paper/` rather than fix path with `\bibliography{paper/Bibliography_base}` from repo root | Keep bib at root; symlink; multiple bib files | Cleanest: paper folder is self-contained. Single source of truth for the bib in the same dir as the paper |

## Codex Substantive Review of Intro (2026-05-01)

Codex (top-tier marketing academic persona, with industry awareness) delivered a sharp critique. Five high-leverage moves:

1. **Reframe around the measurement-refresh problem under costly experimentation**, not around the calibration-factor practice. Calibration factors enter as the operational object, not the raison d'être. Lifts contribution ceiling beyond Meta-specific.
2. **Drop "first decision-theoretic VoI framework" claim outright.** Runs straight into Blattberg 1979 (cited in the same paragraph as ancestor). Narrow to "advertiser-level VoI for refreshing a reusable calibration factor under platform-supplied priors and lumpy RCT costs."
3. **Replace contribution #3 (three-regime decomposition) with selection-corrected platform priors.** Codex pushes back on Brett's earlier downgrade of this contribution. Argument: the three-regime structure is an organizing device, not a contribution; the substantive academic claim is "naive priors built from self-selected CL advertisers can be directionally wrong for cold-start population."
4. **Cost-justified critical cutoffs `c*` should be the central empirical exhibit**, not MSE distributions. Converts "diminishing returns to second RCT" into a sharp threshold: "for X% of Type A advertisers the implied `c*` is below $25K." Reshapes Section 4 of the outline.
5. **Make the framework robust to a null on Type B.** Keep three-regime labels as empirical bins on a *continuous* prior-precision dimension. Protects the paper if Type B doesn't differ meaningfully from Type A.

Three asks delivered to Brett — awaiting his rulings on:
- Revisit the selection-corrected prior demotion (Move 3)?
- Adopt cost-justified `c*` as central empirical exhibit (Move 4)?
- Reframe opening around measurement-refresh (Move 1)?

Brett paused review of these to handle the Overleaf prep before locking framing.

## Verification Results

| Check | Result | Status |
|-------|--------|--------|
| `paper/paper.tex` compiles after bib move | Yes — output `paper.pdf`, 2 pages, 242990 bytes | PASS |
| `git mv` correctly registered the rename | Yes — `R  Bibliography_base.bib -> paper/Bibliography_base.bib` in `git status` | PASS |
| Page count preserved (still 2) | Yes | PASS |

## Open Questions / Blockers

- [ ] Brett to rule on the three Codex moves (selection-corrected priors, `c* `as central exhibit, reframing the opening). Once settled, draft a revised Introduction.
- [ ] Pre-commit hygiene before pushing to GitHub for Overleaf import: add `paper/*.pdf`, `paper/*.aux`, `paper/*.log`, `paper/*.out`, `paper/*.bbl`, `paper/*.blg` to `.gitignore`. Currently `paper/paper.pdf` is showing as untracked.
- [ ] `.claude/settings.json` is showing as modified — worth a quick glance before committing since it's team-shared.

## Next Steps

- [ ] Brett's call on Codex moves.
- [ ] Commit + push for Overleaf import (separate from the framing decisions — can ship now if Brett wants Overleaf access immediately and revise framing later).
- [ ] After framing decisions: revised intro draft (still 2 pages, still PIE-style economy).

## Process Learnings

- [LEARN:workflow] When Brett asks for "Codex's assessment as an academic," the rescue-subagent pattern is right (full files, persona, structured dimensions). Don't try to do this myself — Codex is a separate model and provides genuinely independent perspective.
- [LEARN:workflow] When the user says "I want to pause for a moment" + asks a logistics question, treat it as a hard interrupt — handle the logistics fully before resuming the substantive work.
