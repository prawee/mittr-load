# Tasks

## 1. Git configuration

- [x] 1.1 Add `upstream` remote pointing to `https://github.com/caidaoli/ccLoad.git` and verify with `git remote -v` that both `origin` and `upstream` are listed
- [x] 1.2 Fetch upstream branches with `git fetch upstream` and verify `upstream/master` exists with `git branch -r | grep upstream`

## 2. Documentation

- [x] 2.1 Create `docs/upstream-sync.md` with a numbered sync procedure (fetch → merge → resolve conflicts → verify → push) and verify the file exists and is readable
- [x] 2.2 Add the protected customization file list to `docs/upstream-sync.md` with glob patterns and verify each pattern matches at least one existing file on `develop`
- [x] 2.3 Record the 17 duplicate-commit baseline in `docs/upstream-sync.md` and verify the list matches `git log --oneline --first-parent develop ^41c7ebed` filtered for non-custom commits
- [x] 2.4 Add conflict resolution guidance for protected files to `docs/upstream-sync.md` and verify the guidance explains which side to keep and why

## 3. Verification

- [x] 3.1 Run `openspec validate upstream-sync-structure --strict` and verify it passes with no errors
- [x] 3.2 Review `docs/upstream-sync.md` against the spec scenarios and verify each scenario is covered by the documented procedure