# Proposal

## Why

Upstream changes from `caidaoli/ccLoad` reach `develop` only through ad hoc merges with no configured remote, no documented procedure, and no protection for Mittr customizations (rebrand, release, CI, Docker). This has left 17 cherry-picked duplicate commits on `develop` and makes every future sync a manual, error-prone exercise that risks overwriting customizations.

## What Changes

- Add an `upstream` git remote pointing to `https://github.com/caidaoli/ccLoad.git` so upstream commits can be fetched without touching `origin`.
- Document a repeatable sync procedure in `docs/upstream-sync.md`: fetch upstream, merge `upstream/master` into `develop`, resolve conflicts in protected customization files, verify, and push.
- Define the protected customization file areas that must never be overwritten by upstream: `docker-compose.mittr*.yml`, `.env.mittr*.example`, `README.mittr.md`, `web/brand-*-mittr.svg`, `web/favicon-mittr.*`, `scripts/mittr_*`, `.github/workflows/mittr-*`, `.github/workflows/release-branch-image.yml`, `openspec/`.
- Record the current duplicate-commit situation (17 cherry-picked duplicates already present in `origin/master`) as a known baseline so future syncs do not re-introduce them.

## Capabilities

### New Capabilities
- `upstream-sync`: The repeatable procedure for bringing upstream `caidaoli/ccLoad` changes into `develop` while preserving Mittr customizations, including remote configuration, merge steps, protected file list, and verification.

### Modified Capabilities
<!-- None. No existing capability requirements change. -->

## Impact

- **Git configuration**: new `upstream` remote added to the repository.
- **Documentation**: new `docs/upstream-sync.md` describing the procedure.
- **No code changes**: this change does not modify application code, APIs, or dependencies.
- **Future syncs**: every subsequent upstream merge follows the documented procedure instead of ad hoc merges.