---
name: pr
description: Prepare the current branch for a clean pull request - check conflicts against main, review commits, run lint/type checks, generate a grouped PR summary, then push on approval. Use when the user wants to open or prepare a PR.
---

# PR Preparation Skill

Prepare the current branch for a clean pull request.

## Steps

1. **Fetch latest**
   ```bash
   git fetch origin main
   ```

2. **Check for conflicts**
   ```bash
   git merge-tree $(git merge-base HEAD origin/main) HEAD origin/main
   ```
   - If conflicts exist: list them and ask before proceeding
   - Show which files conflict and why

3. **Review all commits on this branch**
   ```bash
   git log origin/main..HEAD --oneline
   git diff origin/main...HEAD --stat
   ```

4. **Run quality checks** (if available in project)
   - Lint: `npx eslint . --ext .js,.vue` or project equivalent
   - Type check if applicable
   - Report any issues found

5. **Generate PR summary**
   - Group changed files by layer (database / backend / frontend / config / docs)
   - Summarize what changed and why
   - List any breaking changes
   - List any migration files that need manual review

6. **Present to user**
   ```
   Branch: feature/xxx → main
   Commits: N
   Files changed: N (+lines / -lines)

   Summary:
   - [grouped changes]

   Conflicts: None / [list]
   Quality: All clean / [issues]

   Ready to push and create PR?
   ```

7. **On approval**: Push and create PR with generated summary
8. **On feedback**: Address issues first

## Rules

- NEVER force push without explicit user approval
- NEVER push to main/master directly
- If there are uncommitted changes, ask whether to commit first
- If branch is behind main, suggest rebase and ask before doing it
