# upstream-sync Specification

## Purpose

Defines the repeatable procedure for bringing upstream `caidaoli/ccLoad` changes into `develop` while preserving Mittr customizations, including remote configuration, merge steps, protected file list, and verification.

## Requirements

### Requirement: Upstream remote is configured
The repository SHALL have a git remote named `upstream` pointing to `https://github.com/caidaoli/ccLoad.git`, separate from `origin`.

#### Scenario: Remote exists
- **WHEN** a developer runs `git remote -v`
- **THEN** an `upstream` remote is listed with URL `https://github.com/caidaoli/ccLoad.git`

#### Scenario: Fetch upstream
- **WHEN** a developer runs `git fetch upstream`
- **THEN** upstream branches are fetched without affecting `origin`

### Requirement: Sync procedure is documented
A document at `docs/upstream-sync.md` SHALL describe the step-by-step procedure for merging upstream `master` into `develop`, including conflict resolution guidance for protected files.

#### Scenario: Document exists
- **WHEN** a developer opens `docs/upstream-sync.md`
- **THEN** the document contains a numbered list of sync steps from fetch to push

#### Scenario: Conflict guidance
- **WHEN** a developer follows the sync procedure and encounters a conflict in a protected file
- **THEN** the document explains which side to keep and why

### Requirement: Protected customization files are identified
The following file areas SHALL be treated as Mittr-owned and never overwritten by upstream changes: `docker-compose.mittr*.yml`, `.env.mittr*.example`, `README.mittr.md`, `web/brand-*-mittr.svg`, `web/favicon-mittr.*`, `scripts/mittr_*`, `.github/workflows/mittr-*`, `.github/workflows/release-branch-image.yml`, `openspec/`.

#### Scenario: Merge conflict in protected file
- **WHEN** a sync merge produces a conflict in a protected file
- **THEN** the developer keeps the `develop` (Mittr) version unless the upstream change is explicitly approved

#### Scenario: Upstream adds a new protected-area file
- **WHEN** upstream adds a file matching a protected pattern
- **THEN** the file is not merged into `develop` without explicit review

### Requirement: Duplicate commits are not re-introduced
The 17 cherry-picked duplicate commits currently on `develop` (all already present in `origin/master` under different hashes) SHALL be recorded as a known baseline. Future syncs SHALL NOT re-introduce duplicates by cherry-picking commits that already exist in `origin/master`.

#### Scenario: Sync after baseline
- **WHEN** a developer runs the sync procedure after this change is archived
- **THEN** the merge brings in only commits not already present in `origin/master`

#### Scenario: Duplicate detected
- **WHEN** a sync would introduce a commit whose subject line already exists in `origin/master`
- **THEN** the developer skips that commit and records it in the sync log