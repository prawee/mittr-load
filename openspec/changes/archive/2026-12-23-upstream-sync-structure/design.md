# Design

## Context

See proposal.md - Why. The repository currently has only `origin` (prawee/mittr-load). Upstream `caidaoli/ccLoad` changes arrive via ad hoc merges. All 17 non-custom develop-only commits are cherry-picked duplicates already in `origin/master`. Protected customization files (rebrand, release, CI, Docker, OpenSpec) exist only on `develop`.

## Goals / Non-Goals

**Goals:**
- Add `upstream` remote for clean fetch without touching `origin`.
- Document a repeatable merge procedure that preserves Mittr customizations.
- Record the duplicate-commit baseline so future syncs do not re-introduce them.

**Non-Goals:**
- Rewriting git history (no rebase, no force-push).
- Automating the sync (manual procedure is intentional for review).
- Changing application code, APIs, or dependencies.

## Decisions

### 1. Remote name: `upstream`
Use the conventional `upstream` name rather than `ccload` or `caidaoli`. This is the standard git convention for fork-based workflows and is immediately recognizable to contributors.

### 2. Merge strategy: `git merge upstream/master` into `develop`
Use a merge commit rather than rebase or cherry-pick. Rationale:
- Merge preserves the full upstream history and makes future syncs incremental.
- Rebase would rewrite 369+ commits and require force-push, breaking collaborators.
- Cherry-pick is what caused the current duplicate problem.

Alternative considered: `git merge --squash` — rejected because it loses per-commit attribution and makes conflict resolution harder to trace.

### 3. Protected file list: explicit glob patterns
Document exact glob patterns (`docker-compose.mittr*.yml`, `web/brand-*-mittr.svg`, etc.) rather than a directory-level rule. Rationale: upstream may add files in the same directories (e.g., `docker-compose.yml`), and a directory-level rule would block legitimate upstream changes.

### 4. Conflict resolution rule: keep `develop` side by default
When a conflict occurs in a protected file, keep the `develop` (Mittr) version unless the upstream change is explicitly approved. Rationale: customizations are intentional and tested; upstream has no knowledge of them.

### 5. Duplicate baseline: record in sync log
The 17 known duplicates are recorded in `docs/upstream-sync.md` as a baseline. Future syncs check `git log --oneline upstream/master ^origin/master` to identify genuinely new commits. Rationale: avoids re-cherry-picking commits that already exist under different hashes.

## Risks / Trade-offs

- **Risk**: Upstream rewrites history (force-push) → **Mitigation**: Use `git fetch upstream` (not `--prune` by default) and merge by commit hash, not branch name, when history diverges.
- **Risk**: Protected file patterns are too broad and block legitimate upstream changes → **Mitigation**: Patterns are file-specific globs, not directory-level. Review each pattern when upstream adds new files in the same area.
- **Risk**: Manual procedure is error-prone → **Mitigation**: Documented step-by-step with conflict resolution guidance and verification checklist.
- **Trade-off**: Merge commits accumulate over time → **Acceptable**: Preserves history and is standard for fork-based workflows.