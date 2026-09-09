# DOCTRINE.md - hummbl-huaomp

**Status:** v0.1
**Steward:** HUMMBL Research Institute

## 1. Thesis

HUAOMP is a structured exploration methodology that forces analysis through six orthogonal lenses before converging on a solution. It prevents premature narrowing - the tendency to lock onto the first reasonable approach without examining the full solution space.

The framework is designed for intent-to-spec generation, scope expansion, decision making, and architecture design. HUAOMP is a methodology, not a join algebra; meetings between disciplines are classified separately by the HUMMBL Join Taxonomy.

## 2. The Six Lenses

- **H - Holistic**: How does this fit into the whole system?
- **U - Universal**: What principles apply regardless of implementation?
- **A - Absolute**: What are the hard boundaries and constraints?
- **O - Omni**: What does this look like from every stakeholder's perspective?
- **M - Meta**: What are the assumptions behind our assumptions?
- **P - Paradigmatic**: What would a fundamentally different approach look like?

## 3. Usage Pattern

1. DIVERGE: Apply all 6 lenses to generate findings (no filtering)
2. COLLECT: Aggregate all findings into a unified view
3. CONFLICT: Identify tensions between lenses
4. CONVERGE: Synthesize into a recommendation that respects all lenses
5. DOCUMENT: Record which lens contributed which requirement

## 4. Integration

HUAOMP (explore) -> Base120 (model) -> MTSMU (verify) -> Governance (deploy)

## 5. Open questions

- How should HUAOMP handle time-critical incidents where full 6-lens analysis is too slow?
- Should the framework be extended with additional lenses for specific domains?
