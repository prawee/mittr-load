# Design

## Context

ccLoad is a mature, single-binary Go gateway with no formal specs; behavior lives in README, `.claude/agent-guide/` contracts, and code. This change writes the initial spec baseline. See proposal.md for motivation.

## Goals / Non-Goals

**Goals:**
- A reviewable spec baseline covering the nine core capabilities, accurate to current behavior.
- Specs written as observable behavior contracts (inputs, outputs, error conditions), not implementation details.

**Non-Goals:**
- No code changes, no behavior changes.
- Not covering every endpoint or setting — only core capabilities; minor features can be added later via normal changes.
- Not documenting internal module layout or database schema.

## Decisions

- **Capability boundaries follow the agent-guide contract split** (routing, proxy/failover, protocol, upstream, billing, runtime/admin, privacy, reasoning) rather than code packages, so specs stay stable when internals refactor.
- **Flat `specs/<capability>/spec.md` layout** — the project has no existing organization; flat matches OpenSpec defaults and keeps paths short.
- **Source of truth for each requirement**: README feature lists first, then `.claude/agent-guide/*.md` contracts, then code. Where sources conflict, the code wins and the conflict is noted in the spec's scenarios.
- **Requirements kept at behavior level** (SHALL statements + WHEN/THEN scenarios) so they can be validated by tests or manual checks without reading internals.

## Risks / Trade-offs

- [Specs may drift from code as the project evolves] → Future changes must update specs via delta specs and archive; `openspec validate` catches structural issues.
- [Baseline written from docs may miss edge-case behavior] → Specs describe the documented contract; gaps surface when a change touches them and gets refined via MODIFIED deltas.
- [Nine capabilities is a lot of surface to review] → Each spec is short (5–9 requirements); review can be done per file.

## Migration Plan

No deployment. Files land under `openspec/specs/` after the change is archived (`openspec archive document-core-capabilities`). Rollback = delete the spec files.

## Open Questions

- None blocking. Whether to also spec deployment/storage capabilities can be decided later.