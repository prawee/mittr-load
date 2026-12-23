# Upstream Sync Procedure

This document describes the repeatable procedure for bringing upstream `caidaoli/ccLoad` changes into `develop` while preserving Mittr customizations.

## Sync Procedure

### 1. Fetch upstream

```bash
git fetch upstream
```

This fetches the latest commits from `https://github.com/caidaoli/ccLoad.git` without affecting `origin`.

### 2. Identify new commits

```bash
git log --oneline upstream/master ^origin/master
```

This lists commits in upstream that are not yet in `origin/master`. Review these commits to understand what changes are coming.

### 3. Merge upstream into develop

```bash
git checkout develop
git merge upstream/master
```

Use a merge commit (not rebase or cherry-pick) to preserve the full upstream history and make future syncs incremental.

### 4. Resolve conflicts

When conflicts occur:

- **Protected customization files** (see list below): Keep the `develop` (Mittr) version unless the upstream change is explicitly approved.
- **Other files**: Review the conflict and resolve based on the intent of both changes.

After resolving conflicts:

```bash
git add <resolved-files>
git commit
```

### 5. Verify

```bash
# Check that protected files are intact
git diff develop HEAD -- docker-compose.mittr*.yml .env.mittr*.example README.mittr.md web/brand-*-mittr.svg web/favicon-mittr.* scripts/mittr_* .github/workflows/mittr-* .github/workflows/release-branch-image.yml openspec/

# Run tests if applicable
# Build and verify the application works
```

### 6. Push

```bash
git push origin develop
```

### 7. Release branch pushes

The `release` branch is wired to `.github/workflows/release-branch-image.yml`, which creates a new stable release (patch bump from the latest stable tag) on **every push**. When pushing a commit to `release` that should NOT trigger a release — for example a `docker-compose.mittr*.yml` image bump like `chore: update mittr release image to vX.Y.Z` — the commit message **must** end with `[skip release]`:

```bash
git commit -m "chore: update mittr release image to v0.0.10 [skip release]"
git push origin release
```

The workflow skips tag/release creation when the head commit message contains `[skip release]`. To cut an actual release, push to `release` without the marker (the workflow auto-bumps the patch version), or use `workflow_dispatch` with an explicit `release_version` input.

## Protected Customization Files

The following file areas are Mittr-owned and must never be overwritten by upstream changes:

- `docker-compose.mittr*.yml`
- `.env.mittr*.example`
- `README.mittr.md`
- `web/brand-*-mittr.svg`
- `web/favicon-mittr.*`
- `scripts/mittr_*`
- `.github/workflows/mittr-*`
- `.github/workflows/release-branch-image.yml`
- `openspec/`

When a merge conflict occurs in a protected file, keep the `develop` (Mittr) version unless the upstream change is explicitly approved. Customizations are intentional and tested; upstream has no knowledge of them.

## Duplicate Commit Baseline

The following 17 cherry-picked duplicate commits currently exist on `develop` (all already present in `origin/master` under different hashes). Future syncs must not re-introduce duplicates by cherry-picking commits that already exist in `origin/master`.

| develop commit | origin/master commit | subject |
|---|---|---|
| `f66589d0` | `9da12fbf` | fix(proxy): harden provider compatibility and usage accounting |
| `e19b899d` | `ec5cd124` | fix(codebuddy): replace Claude Code identity with default system prompt |
| `6dbf2733` | `e18618f9` | fix(codex): keep input item status on the upstream send boundary |
| `ccc1c8df` | `44d444d4` | fix(anthropic): stop Claude 5.5 forced tool_choice from cooling models |
| `a65a7da9` | `002334aa` | refactor(opencode): drop the anonymous /inference channel |
| `995799f2` | `e349af22` | fix(gemini): expose token limits in the /v1beta/models list |
| `02f4fac7` | `50877a0a` | fix(vertex): default the credential location to global |
| `1d6e6d63` | `c200c91a` | fix(proxy): refuse cross-origin upstream redirects |
| `fc77237f` | `a935bccc` | fix(oauth): return reauthorized channels to rotation for every provider |
| `cc3d2457` | `452e5f26` | fix(antigravity): list models from the catalog filtered by the account |
| `08e0dc70` | `131d707d` | fix(anthropic): keep cache breakpoints off blank text blocks |
| `1fdcfa5e` | `0882fc98` | feat(routing): let Codex guardian subagents inherit the parent thread's affinity |
| `dda25597` | `8b004f55` | fix(codex): refresh credentials a day before expiry with retry backoff |
| `9903a561` | `b07a877c` | feat(vertex): route us/eu multi-region locations to REP hosts |
| `58db46b8` | `ab5fec60` | fix(proxy): return prompt-too-long and Gemini prompt blocks as client errors |
| `b6d1eb88` | `5a2dbadb` | chore(protocol): sync CLIProxyAPI core to fork/v11.8.0 |
| `61b3d29b` | `d8eb3372` | fix(proxy): end truncated Chat streams with an error, accept Anthropic stop_reason |

When syncing, check `git log --oneline upstream/master ^origin/master` to identify genuinely new commits. If a commit's subject line already exists in `origin/master`, skip that commit and record it in the sync log.

## Conflict Resolution Guidance

### Protected files

When a conflict occurs in a protected file (see list above):

1. **Keep the `develop` side by default**: `git checkout --ours <file>`
2. **Review the upstream change**: If the upstream change is a bug fix or security patch that does not conflict with the customization, manually merge the change into the `develop` version.
3. **Document the decision**: If you keep the `develop` version, note why in the merge commit message.

### Non-protected files

When a conflict occurs in a non-protected file:

1. **Review both sides**: Understand what each side is trying to accomplish.
2. **Merge manually**: Combine the changes if possible, or choose the side that best fits the project's goals.
3. **Test**: Verify the resolved code works as expected.

### Upstream adds a new protected-area file

If upstream adds a new file that matches a protected pattern (e.g., `docker-compose.upstream.yml`), do not merge it into `develop` without explicit review. The protected patterns are file-specific globs, not directory-level rules. Review each pattern when upstream adds new files in the same area.

## Verification Checklist

Before pushing a sync merge:

- [ ] All protected files are intact (no upstream changes leaked in)
- [ ] The application builds successfully
- [ ] Tests pass (if applicable)
- [ ] No duplicate commits were introduced
- [ ] The merge commit message documents any protected-file conflict resolutions