# hummbl-huaomp

**HUAOMP: Holistic, Universal, Absolute, Omni, Meta, Paradigmatic** -- HUMMBL's 6-lens analytical framework for maximum epistemic breadth in intent-to-spec generation and scope expansion.

## What This Is

HUAOMP is a structured exploration methodology that forces analysis through six orthogonal lenses before converging on a solution. It prevents premature narrowing -- the tendency to lock onto the first reasonable approach without examining the full solution space.

HUAOMP is a methodology, not a join algebra. Meetings between disciplines
are classified separately by the HUMMBL Join Taxonomy (`operator @
altitude`). See [Join Taxonomy Crosswalk](docs/research/join-taxonomy-crosswalk.md).
Lenses select which operator to consider; they are not the operators.

The framework is designed for:
- **Intent-to-spec generation**: Turning vague requirements into comprehensive specifications
- **Scope expansion**: Discovering requirements, edge cases, and implications that initial analysis misses
- **Decision making**: Ensuring all relevant perspectives are considered before committing
- **Architecture design**: Exploring the full design space before selecting an approach

## The Six Lenses

### H -- Holistic
*How does this fit into the whole system?*

Examines the change in context of the entire system, organization, and ecosystem. Identifies upstream/downstream dependencies, stakeholder impacts, and emergent effects that only appear at the system level.

### U -- Universal
*What principles apply regardless of implementation?*

Identifies invariants, fundamental constraints, and universal truths that hold across all possible solutions. These are the non-negotiable requirements that any approach must satisfy.

### A -- Absolute
*What are the hard boundaries and constraints?*

Maps the absolute limits: performance floors, security requirements, compliance mandates, resource budgets, time constraints. These are binary -- met or not met.

### O -- Omni
*What does this look like from every stakeholder's perspective?*

Rotates through all affected parties: end users, operators, developers, security teams, compliance officers, business stakeholders, adjacent systems. Each perspective reveals different requirements.

### M -- Meta
*What are the assumptions behind our assumptions?*

Examines the reasoning process itself. Questions the framing, challenges hidden assumptions, identifies cognitive biases, and asks whether we're solving the right problem.

### P -- Paradigmatic
*What would a fundamentally different approach look like?*

Explores alternative paradigms: different architectures, different technologies, different mental models. Forces consideration of approaches that don't fit the current paradigm but might be superior.

## Usage Pattern

```
1. DIVERGE: Apply all 6 lenses to generate findings (no filtering)
2. COLLECT: Aggregate all findings into a unified view
3. CONFLICT: Identify tensions between lenses (these are the interesting parts)
4. CONVERGE: Synthesize into a recommendation that respects all lenses
5. DOCUMENT: Record which lens contributed which requirement
```

## When to Use HUAOMP

- Before designing a new system or major feature
- When a decision has high stakes and low reversibility
- When initial analysis feels too narrow or obvious
- When stakeholders disagree (often means different lenses are in conflict)
- When exploring a new domain or problem space

## When NOT to Use HUAOMP

- Trivial changes (typo fixes, config tweaks)
- Well-understood, low-risk modifications
- Time-critical incidents (use MTSMU instead)
- Tasks where the solution space is already well-explored

## Structure

```
docs/
  methodology.md          # Complete HUAOMP protocol specification
  lens-guide.md           # Deep dive into each lens with examples
  facilitation-guide.md   # How to run HUAOMP sessions
  case-studies.md         # Real examples of HUAOMP in action
  references.md           # Bibliography and intellectual lineage
  research/join-taxonomy-crosswalk.md  # HUAOMP lenses vs join operators (draft)
src/                      # HUAOMP tooling (templates, validators)
tests/                    # Protocol compliance tests
examples/                 # Annotated analysis sessions
```

## Integration with HUMMBL

HUAOMP is the *exploration methodology* in HUMMBL's analytical stack:

```
HUAOMP (explore) --> Base120 (model) --> MTSMU (verify) --> Governance (deploy)
```

- **HUAOMP** expands the solution space and discovers requirements
- **Base120** provides mental models to structure understanding
- **MTSMU** provides evidence discipline to verify findings
- **Governance** provides controls for safe deployment

## Intellectual Lineage

HUAOMP draws from:
- De Bono's Six Thinking Hats (parallel thinking, structured perspectives)
- TRIZ (systematic inventive thinking, contradiction analysis)
- Soft Systems Methodology (multiple perspectives on complex problems)
- Cynefin Framework (domain-appropriate reasoning strategies)
- HUMMBL Base120 mental model taxonomy

## Related HUMMBL Repos

- [hummbl-mtsmu](https://github.com/hummbl-io/hummbl-mtsmu) (internal repo — fleet members only) -- Evidence-first verification methodology
- [base120](https://github.com/hummbl-io/base120) (internal repo — fleet members only) -- Mental model framework
- [HUMMBL-Unified-Tier-Framework](https://github.com/hummbl-io/HUMMBL-Unified-Tier-Framework) (internal repo — fleet members only) -- Problem complexity classification
- [hummbl-governance](https://github.com/hummbl-io/hummbl-governance) (internal repo — fleet members only) -- Runtime safety primitives

## License

MIT. See [LICENSE](LICENSE).
