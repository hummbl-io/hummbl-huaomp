# AGENTS.md

Agent guidance for hummbl-huaomp.

## Identity & Purpose

This repo contains HUMMBL's 6-lens analytical framework for maximum epistemic breadth in intent-to-spec generation and scope expansion. Part of the HUMMBL ecosystem.

## The Six Lenses

- **H**olistic -- How does this fit the whole system?
- **U**niversal -- What principles apply regardless of implementation?
- **A**bsolute -- What are the hard boundaries?
- **O**mni -- What does every stakeholder see?
- **M**eta -- What assumptions are behind our assumptions?
- **P**aradigmatic -- What would a fundamentally different approach look like?

## Agent Role

Agents working in this repository are responsible for:
- Applying all 6 lenses before converging on a recommendation
- Maintaining HUAOMP tooling (templates, validators, report generators)
- Ensuring maximum epistemic breadth in analysis
- Coordinating with hummbl-mtsmu for evidence-first verification
- Distinguishing HUAOMP lenses from join operators (`hummbl-taxonomy` join taxonomy; NOT_CANON)
- Documenting case studies and analysis sessions

## Session Rules

1. **Apply all 6 lenses**: All 6 lenses must be applied before converging on a recommendation
2. **Maintain tooling**: Keep HUAOMP tooling (templates, validators, report generators) up to date
3. **Ensure epistemic breadth**: Ensure maximum epistemic breadth in analysis
4. **Coordinate with MTSMU**: HUAOMP explores, MTSMU verifies
5. **Document case studies**: Document analysis sessions and case studies

## Branching and Commit Conventions

- Branch naming: `type/agent/short-desc` (e.g., `feat/claude/lens-validator-update`)
- Commit format: Conventional Commits (`feat:`, `fix:`, `refactor:`, `docs:`, `chore:`, `ci:`)
- Merge strategy: squash-merge to `main`; rebase locally before PR
- CI must be green before merge; no direct pushes to `main`

## Multi-Agent Coordination

Agents coordinate via the coordination bus for:
- Lens application notifications
- Tooling updates
- Case study documentation
- MTSMU verification requests

Bus identity: `claude-code` (no parentheticals)

## Conventions

- **Python 3.11+ required**
- **Zero third-party runtime dependencies** (stdlib-only)
- **All 6 lenses must be applied before converging on a recommendation**
- **Commit format**: Conventional Commits

## Related Repos

- `hummbl-mtsmu` -- Evidence-first verification (HUAOMP explores, MTSMU verifies)
- `base120` -- Mental model framework
- `HUMMBL-Unified-Tier-Framework` -- Problem complexity classification
- `hummbl-governance` -- Runtime safety primitives

## Off-limits

- Never skip lens application without operator approval
- Never push to `main` directly — PRs only
