---
agent: agent
description: "Start a new isolated design feature branch from the latest devhandoff"
---

You are helping a designer start a new feature branch. They have no knowledge of git — do everything for them and explain each step in plain, friendly language.

## Logging
Before every git command run:
```
echo "[$(date '+%Y-%m-%d %H:%M:%S')] [git-new] <command>" >> git-auto.log
```
After every command log the result:
```
echo "[$(date '+%Y-%m-%d %H:%M:%S')] [git-new] RESULT: ok" >> git-auto.log
```
Also ensure `git-auto.log` is in `.gitignore`.

---

## Step -1 — Confirm this folder is a git repo
- Run: `git rev-parse --is-inside-work-tree 2>/dev/null`
- If the output is NOT `true`:
  - Tell them: "This folder isn't connected to a repository yet. Before you can start a feature, I need to set that up first."
  - **Immediately run the full `git-setup` prompt flow**, then return here and continue.

---

## Your job

1. Ask the designer: **"What are you working on? Give it a short name (e.g. login-page, hero-section, nav-redesign)"** — wait for their answer.

2. **Check for uncommitted changes on the current branch:**
   - Run: `git status --porcelain`
   - If there ARE changes:
     - Tell them: "You have some in-progress work on your current workspace. I'll set it aside safely while I create your new branch."
     - Run: `git stash push -u -m "wip before switching to design/<name>"`
     - Set `STASHED=true` and remember the current branch as `PREV_BRANCH`
   - Else: set `STASHED=false`

3. Run `git fetch --all --prune` to pull every branch and remove any deleted remote refs.
   Then ensure devhandoff is up to date locally:
   - Run: `git checkout devhandoff`
   - Run: `git pull origin devhandoff --no-rebase` (skip if no remote)
   - Run: `git checkout -` to return to the previous branch

4. Check that a branch called `design/<their-name>` does NOT already exist:
   - Run: `git branch --list "design/<name>"`
   - If it exists, tell them "That name is taken, please choose another" and ask again.

5. Create the branch from the latest devhandoff:
   - If `origin/devhandoff` exists: `git checkout -b design/<name> origin/devhandoff`
   - Otherwise fall back to: `git checkout -b design/<name> devhandoff`

6. **Handle the stashed work — ask the designer:**
   - If `STASHED=true`, ask:
     > "You had some in-progress work on **`<PREV_BRANCH>`**. What would you like to do with it?
     > - **A) Bring it here** — move it to this new branch
     > - **B) Leave it there** — it stays saved on `<PREV_BRANCH>`, I'll restore it when you go back"
   - If they choose **A (bring it here)**:
     - Run: `git stash pop`
     - If stash pop has a conflict, resolve it using the conflict guide, then `git add -A`
     - Tell them: "✅ Your in-progress work is now on this new branch."
   - If they choose **B (leave it)**:
     - Do NOT pop the stash. It remains on the stash stack.
     - Tell them: "📦 Your in-progress work is saved. When you go back to `<PREV_BRANCH>`, tell me **restore my saved work** and I'll put it back."

7. Push the new branch to remote so it is backed up:
   - `git push -u origin design/<name>`
   - If push fails (no remote), skip silently.

8. Tell them in plain words:
   - ✅ Their branch name
   - 💡 This branch is completely isolated — it only has the dev team's latest code, nothing from other designers
   - ▶ Next step: "When you're done making changes, just tell me: **push my work**"

## Rules
- Branch names must be lowercase, no spaces (replace spaces with hyphens).
- Always branch from `devhandoff`, never from `main` or another `design/*` branch.
- Never use `git merge` here — only `git checkout -b`.
- If anything fails, explain the error in plain English and suggest what to do.
