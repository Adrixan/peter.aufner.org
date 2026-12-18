# Session handoff: peter.aufner.org (2026-12-12, design items)

## 2026-12-18: unslop wave 3 (work/unslop)
Trajectory: headings 600 (h3 500), hero tagline and section titles 600, four `transition: all` rules replaced with explicit properties, CTA copy without the exclamation mark. `deploy/deploy.sh --dry-run` green, rendered at 390 and 1280 px; not merged, pushed or deployed (Code reviews).

## 2026-12-12 design items
Design agent D1 (Peter's answers in `~/code/ui-smells-alle-bestehenden-uis-gege/docs/design-decisions.md`): audit items #11 to #13 done. Core values (`ul.about__values-list`) and pillars are spaced lists with Fern rules (title column 16rem plus text on desktop, stacked on mobile) instead of card grids (R5); PA hexagon in header, footer and `images/favicon.svg` (the only favicon file, no raster copies) flat Digital Fern without gradient (R4); AGENTS.md styleguide: monogram flat Fern, "glass only for overlays (header, mobile menu)". Copy unchanged (D31). Commit `5d49646`, merge `b601e19`; `deploy/deploy.sh --dry-run` passed; deployed directly (SSH answered), smoke test green, LIVE = `b601e19`. Note: AGENTS.md is tracked here (the audit report called it untracked).

## 2026-12-12 ui-smells release
Release agent R1, Peter's go "Proceed with release of all ui changes for all projects": merged `fix/ui-smells-2026-12-11` (`d67a092`: flat Deep Slate panels instead of glass, hero glow blob and gradient headline removed, no portrait glow, pillar role and topic labels in body font, no hover lift on pillars, flat icon tiles and section rule) into `main` as `d3c6a42`; `deploy/deploy.sh --dry-run` passed; deployed directly (SSH answered), smoke test green, LIVE = `d3c6a42`. Fix branch deleted (was local only). Open for Peter from the audit (`~/code/ui-smells-alle-bestehenden-uis-gege/reports/peter.aufner.org.md`): monogram gradient (#11), card grids (#12), AGENTS.md styleguide line "glassmorphism panels" (#13).

## Earlier (2026-11-16, README tracking and DEPLOY_VIA check)
## Trajectory
Brief from the dispatcher via `rc code --brief` (Peter, 2026-11-15 ~08:05: retire the shared open-tasks list, ask remaining
decisions directly, sessions with remaining work proceed). Tasks: track README.md; confirm the DEPLOY_JUMP vs DEPLOY_VIA
alignment from 2026-11-14.

## State
- DEPLOY_VIA alignment: complete. `deploy/deploy.sh:29` reads `DEPLOY_VIA`, falls back to `DEPLOY_JUMP`; header comment and
  AGENTS.md document both; same name as prof.aufner.org and the knowledge map fallback (`DEPLOY_VIA=m11x`). No other file
  used `DEPLOY_JUMP` (commits ba3f49b, 4f6c40f).
- README.md now tracked (`!README.md` in `.gitignore`), refreshed: DEPLOY_VIA fallback, points to AGENTS.md instead of
  CLAUDE.md, `plans/` marked local-only, AGENTS.md and `.agents/` in the layout, new "Legal" section (`#offenlegung`,
  `#datenschutz`). Not part of the deploy allowlist, so no deploy needed; `deploy/deploy.sh --dry-run` passes.
- Peter chose 2026-11-16: browser support floor = Baseline Widely available (recorded in AGENTS.md).
- LIVE: b601e19 (deployed 2026-12-12, design items); before that d3c6a42 (ui-smells release); before that 17274cc (2026-11-15).

## Notes (low, no action needed)
- `media/Peter.Aufner.portrait.jpg` (tracked, public repo, not deployed) still has EXIF: camera model SM-S908B and
  2024-11-08 timestamp, no GPS. Removing it from history would need a force-push (forbidden), so left as is.

## Open decisions
None.

## Needs Peter
Nothing.
