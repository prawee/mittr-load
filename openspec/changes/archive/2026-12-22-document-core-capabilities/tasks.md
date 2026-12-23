# Tasks

## 1. Review the spec baseline

- [x] 1.1 Write delta specs for the nine capabilities under `openspec/changes/document-core-capabilities/specs/`
- [x] 1.2 Review each spec against README and `.claude/agent-guide/` contracts; fix inaccuracies found during review

## 2. Validate and archive

- [x] 2.1 Run `openspec validate document-core-capabilities --strict` and fix any warnings
- [x] 2.2 Archive the change with `openspec archive document-core-capabilities` so the deltas become main specs under `openspec/specs/`
- [x] 2.3 Verify `openspec list --specs` shows all nine capabilities and `openspec doctor` is clean