---
name: create-pull-request
description: Generate pull requests by comparing the current branch with a base branch (dev, develop, main, or master), analyzing git diff, and creating a structured PR via GitHub CLI. Use when the user asks to create a PR, make a pull request, compare branches, or mentions diff-and-PR workflows.
---

# Create Pull Request

## Overview

Generate comprehensive pull requests by analyzing the git diff between the current branch and a base branch, then creating a well-structured PR using GitHub CLI.

## Base standards (branch, commit, tag, PR)

Align with org **Branch, Commit, Pre-Release, and Release Tagging** SOP unless the repository documents different rules.

### Target branches

- **`dev`** (or **`development`**): general features and bug fixes.
- **`staging`**: pre-production and release-candidate preparation.
- **`main`** / **`production`**: production hotfixes or releases—only when that matches the user’s intent.

### Branch naming (for branches you create)

- Prefixes: `feature/`, `bugfix/`, `hotfix/`, `docs/`, `infra/`, `chore/`, `refactor/`, `improvement/`, plus environment roots `development`, `staging`, `main`/`production` as applicable.
- Lowercase; **hyphens** between words; base names on tasks/tickets when available.

### Commit messages (for local commits you make)

- Format: `type(scope): short summary`.
- **Types**: `feat`, `fix`, `refactor`, `test`, `docs`, `style`, `perf`, `build`, `chore`, `minor` (small UI/behavior tweaks with limited blast radius).
- Reference: [Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).

### Release tags (when the PR is part of a release)

- **Stable**: `vMAJOR.MINOR.PATCH`.
- **Pre-release**: `vMAJOR.MINOR.PATCH-PRERELEASE.BUILD` (e.g. `v1.2.0-rc.1`, `v1.2.0-alpha.1`) or `vX.Y.Z-rcN` if that is what deployment automation expects.

### PR title and description (merge UI)

- **Title**: `[type] Short description` — example: `[feature] Add login form validation`; use `[hotfix]` for critical production fixes when appropriate.
- **Description must include**: what was done; related issue or ticket (if any); screenshots or test results (if applicable); testing instructions.
- **Before submitting**: run `git pull origin <target-base>` (e.g. `git pull origin dev`) so the branch is synced with the base you will open against.
- **Merge strategy**: default to **squash and merge** unless the user or repo policy says otherwise; after merge, delete the feature branch if it is no longer needed; **never** force-push to `main` or `dev` (or other protected shared branches).
- **Size**: avoid very large PRs (e.g. **>500 lines**); suggest splitting when the diff is huge.

## Workflow

### 1. Determine Base Branch

If the user does not specify a base branch, infer from:

- Common base branches: `dev`, `develop`, `main`, `master`
- Which branch current branch was created from
- Org flow: **`dev`** for ongoing work, **`staging`** for pre-release, **`main`** for production-bound or hotfix work
- Default to `dev` if uncertain

### 2. Gather Context

Run these commands in parallel:

```bash
# check current branch and remote status
git status

# get branch history to understand what commits will be included
git log <base-branch>...HEAD --oneline

# get full diff for analysis
git diff <base-branch>...HEAD
```

### 3. Check Push Status

Before creating PR:

- If branch is not pushed or behind remote: ask user if they want to push
- If branch is up to date: proceed to PR creation

### 4. Analyze Changes

Review diff and identify:

- **Core changes**: Functionality added, modified, or removed
- **File categories**: Frontend, backend, database, config, tests, docs
- **Breaking changes**: API changes, schema changes, behavior changes
- **Edge cases**: Potential issues or scenarios to test

### 5. Generate PR Description

Use this template (maps to SOP: what was done, ticket, evidence, testing):

```markdown
## Summary

[1-2 sentence overview of what this PR does and why]

## What Was Done

- **[Category]**: [Specific change description]
- **[Category]**: [Specific change description]

## Related

- Issue / ticket: [number or link, or "None"]

## Testing

### Test Plan

- [ ] [Specific test scenario 1]
- [ ] [Specific test scenario 2]
- [ ] [Specific test scenario 3]

### Testing Instructions

[How a reviewer can verify this change locally or in staging]

## Evidence

[Screenshots, test output, or "N/A — internal/state-only change"]

## Edge Cases

- [Edge case 1 and how it's handled]
- [Edge case 2 and how it's handled]

## Breaking Changes

[List any breaking changes, or "None"]

## Additional Notes

[Any other relevant context, dependencies, or follow-up items]

[DO NOT ADD ANYTHING ELSE TO THE PR DESCRIPTION. ONLY THE TEMPLATE ABOVE. DO NOT ADD AND/OR MENTION CURSOR OR ANY OTHER AI AGENT. ONLY THE TEMPLATE ABOVE.]
[DO NOT ADD "Made with [Cursor](https://cursor.com)" TO THE PR DESCRIPTION.]
```

### 6. Create Pull Request

Use GitHub CLI with proper formatting:

```bash
# if push is needed and approved
git push -u origin HEAD

# create PR with heredoc for proper formatting, run this command in ASK mode, NOT SANDBOX
gh pr create --title "[type] Short description per SOP" --body "$(cat <<'EOF'
[PR description here]
EOF
)"
```

## PR Title Guidelines

Use the **merge-request title** format from the SOP:

- **GitHub PR title**: `[type] Short description`  
  Examples: `[feature] Add login form validation`, `[fix] Correct null handling on profile`, `[hotfix] Restore payment webhook idempotency`

For **local git commits** (not the GitHub PR title), continue using conventional commits:

- Format: `type(scope): description`
- **Types**: `feat`, `fix`, `refactor`, `test`, `docs`, `style`, `perf`, `build`, `chore`, `minor`

**Examples (commits):**

- `feat(auth): add jwt refresh token mechanism`
- `fix(api): handle null values in user profile endpoint`
- `refactor(db): migrate to connection pooling`

## Quality Checklist

Before creating PR, verify:

- [ ] Branch synced: `git pull origin <base>` done before push
- [ ] All commits are included in diff analysis
- [ ] PR description includes what was done, related ticket, evidence (if any), and testing instructions
- [ ] Test plan covers main functionality and edge cases
- [ ] Breaking changes are clearly documented
- [ ] **PR title** uses `[type] Short description`; **commits** use `type(scope): summary` where you control commit messages

## Common Patterns

### Multi-Feature PR

If diff shows multiple distinct features:

- Group changes by feature in the "Changes" section
- Ensure test plan covers each feature
- Consider suggesting split into multiple PRs if too large

### Bug Fix PR

For bug fixes:

- Include `Fixes #issue-number` in description
- Describe bug, root cause, and solution
- Add regression test scenarios to test plan

### Refactoring PR

For refactors:

- Emphasize behavior is unchanged
- Highlight performance or maintainability improvements
- Include before/after metrics if relevant

## Error Handling

**Branch not pushed:**

- Ask user: "The branch needs to be pushed. Push now?"
- If yes: `git push -u origin HEAD`
- If no: inform that PR creation requires pushed branch

**No commits ahead of base:**

- Inform user: "Current branch has no commits ahead of <base-branch>"
- Suggest checking if correct base branch

**GitHub CLI not authenticated:**

- Inform user: "GitHub CLI not authenticated"
- Guide: `gh auth login`

**Merge conflicts:**

- Inform user: "Branch has conflicts with <base-branch>"
- Suggest: `git merge <base-branch>` and resolve conflicts first

## Additional Resources

For commit message standards, check project contribution guidelines (for example `CLAUDE.md` if present).

Do not add `--trailer "Co-authored-by: Cursor <cursoragent@cursor.com>"` to commit commands.
