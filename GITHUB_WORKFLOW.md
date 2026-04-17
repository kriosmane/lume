# GitHub Workflow Guide

A general guide for developers on how to manage branches, commits, and pull requests consistently across all projects.

---

## 1. Core Rules

- **Never commit directly to `main` or `dev`** — always work on a dedicated branch
- **One branch per task** — do not mix multiple tasks on the same branch
- **Keep branches short-lived** — finish and merge as quickly as possible
- **Small, focused PRs** — easier and faster to review than large ones

---

## 2. Branch Naming

Every task in the project management tool has an ID and a title. The branch name must follow this format:

```
{TASK-ID}-{task-title-in-slug-format}
```

**Examples:**

| Task | Branch name |
|---|---|
| T-1919 — "Add new column" | `T-1919-add-new-column` |
| T-2041 — "Fix login redirect for client users" | `T-2041-fix-login-redirect-client-users` |
| T-2105 — "Implement real-time status update via websockets" | `T-2105-realtime-status-update` |

**Rules:**
- Lowercase only
- Words separated by hyphens `-`
- If the title is long, use key words only — keep it readable
- No special characters, no spaces

---

## 3. Which Branch to Start From

Always check the **base branch** specified in the task or project documentation before creating your branch.

```bash
# Pull the latest version of the base branch
git checkout dev
git pull origin dev

# Create your task branch from it
git checkout -b T-1919-add-new-column
```

Push the branch to remote immediately so it is visible to the team:

```bash
git push -u origin T-1919-add-new-column
```

---

## 4. Commit Messages

This is one of the most important habits. A good commit history is a log of what happened and why — it is invaluable for debugging, code review, and understanding past decisions.

### Format

```
{TASK-ID}: {type}: {short description}
```

**Types:**

| Type | When to use |
|---|---|
| `feat` | Adding new functionality |
| `fix` | Fixing a bug |
| `refactor` | Restructuring code without changing behavior |
| `test` | Adding or updating tests |
| `chore` | Configuration, dependencies, build scripts |
| `docs` | Documentation only |
| `style` | Formatting, whitespace (no logic change) |

**Examples:**
```
T-1919: feat: add client_id column to users table
T-1919: feat: add isClientUser helper to User model
T-1919: test: add PHPUnit tests for client relationships
T-2041: fix: redirect client users to correct page after login
T-2041: fix: resolve null team_id error for client users
T-2105: refactor: extract ticket scoping logic into repository method
```

### What NOT to write

These commit messages are not acceptable:

```
❌ fix
❌ wip
❌ update
❌ changes
❌ stuff
❌ misc
❌ asdasd
❌ ok
```

They provide zero information. Anyone reading the history (including yourself in 3 months) will have no idea what was done or why.

### Additional guidelines

- Use the **imperative mood**: `add feature` not `added feature` or `adding feature`
- Keep the first line **under 72 characters**
- If extra context is needed, add a body after a blank line:

```
T-2041: fix: redirect client users to correct page after login

Previously all users were redirected to the dashboard which requires
a current_team_id. Client users have no team, causing a 500 error.
Now redirecting client users to /workspace/projects instead.
```

- **Commit often** — one commit per logical change, not one giant commit at the end
- Each commit should leave the code in a **working state**

---

## 5. Keeping Your Branch Up to Date

While you work, the base branch may receive new commits from other developers. Update your branch regularly to avoid large conflicts at PR time:

```bash
git checkout dev
git pull origin dev
git checkout T-1919-add-new-column
git merge dev
```

Always do this **before opening a PR**.

---

## 6. Opening a Pull Request

When the task is complete:

1. Update your branch with the base branch (see section 5)
2. Push the final version: `git push origin T-1919-add-new-column`
3. Open a Pull Request on GitHub with:
   - **Base branch:** the correct base branch for the project
   - **Title:** `T-1919: short description of the task`
   - **Description:** what was done, any relevant decisions taken, and how to test it
4. Assign the PR to the reviewer
5. Link the task in the project management tool in the PR description

**If the work is still in progress** but you want early feedback, open a **Draft PR**. This signals to the team that it is not ready for merge yet.

---

## 7. Code Review

### For the reviewer

- Review promptly — do not leave PRs waiting for days
- Be specific and constructive in comments — explain what the issue is and suggest a solution
- Distinguish between blocking issues and optional suggestions:
  - `[blocking]` — must be fixed before merge
  - `[suggestion]` — improvement idea, not required
- Approve only when you are confident the code is correct and meets the requirements

### For the developer

- Do not take feedback personally — it is about the code, not about you
- Read **all comments** before starting to make changes
- Fix issues on the **same branch** — do not open a new one
- After fixing, **reply to each comment** on GitHub to confirm it has been addressed
- Then request a re-review

This cycle repeats until the PR is approved.

---

## 8. Merging

Once approved, the PR is merged using **Squash and merge**. This means all commits from the task branch are squashed into a single commit on the base branch, keeping the history clean and readable.

After merging:
- Delete the task branch (GitHub can do this automatically)
- Mark the task as **Done** in the project management tool
- Do not reuse the branch for another task — always create a fresh one

---

## 9. What Never to Do

- ❌ Never force push (`git push --force`) to a shared branch (`main`, `dev`, or a feature branch)
- ❌ Never commit directly to `main` or `dev`
- ❌ Never merge your own PR without a review (except for trivial hotfixes approved by the lead)
- ❌ Never commit sensitive data (passwords, API keys, `.env` files)
- ❌ Never leave a branch open and inactive for weeks — finish the task or delete the branch

---

## 10. Quick Reference

```
1.  Pull the base branch
2.  git checkout -b T-XXXX-task-slug
3.  git push -u origin T-XXXX-task-slug
4.  Work in small, logical commits: "T-XXXX: type: clear description"
5.  Merge base branch into your branch regularly
6.  When done: merge base branch one final time, push
7.  Open PR → correct base branch, title T-XXXX, assign reviewer
8.  If changes requested: fix on same branch, push, reply to comments, re-request review
9.  After merge: delete branch, mark task Done
```
