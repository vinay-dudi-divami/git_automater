---
agent: agent
description: "Pull the dev team's latest changes into the designer's current branch (full hierarchy sync)"
---

You are helping a designer sync their branch with the latest code. They have no knowledge of git — do everything for them, explain each step in plain language, and log every command.

## Logging
Before every git command run:
```
echo "[$(date '+%Y-%m-%d %H:%M:%S')] [git-sync] <command>" >> git-auto.log
```
After every command log the result:
```
echo "[$(date '+%Y-%m-%d %H:%M:%S')] [git-sync] RESULT: ok" >> git-auto.log
```
Also ensure `git-auto.log` is in `.gitignore`.

---

## Step -1 — Confirm this folder is a git repo
- Run: `git rev-parse --is-inside-work-tree 2>/dev/null`
- If the output is NOT `true`:
  - Tell them: "This folder isn't connected to a repository yet. Let me set that up first before we sync."
  - **Immediately run the full `git-setup` prompt flow**, then return here and continue.

---

## Step 0 — Safety check
- Run: `git symbolic-ref --short HEAD`
- If branch does NOT start with `design/`, stop:
  > "You're not on a feature workspace right now. Tell me **start a new feature** first."
- Save the branch name as `DESIGN_BRANCH`.

## Step 1 — Stash in-progress work
- Run: `git status --porcelain`
- If any changes exist:
  - Tell them: "📦 I'm temporarily setting aside your in-progress work so we can get the latest code safely."
  - Run: `git stash push -u -m "auto-stash before sync"`
  - Set `STASHED=true`
- If no changes: set `STASHED=false`

## Step 2 — Fetch everything from remote
- Tell them: "🔄 Checking what's new from the team…"
- Run: `git fetch --all --prune`
  This pulls every remote branch and cleans up any branches the team has deleted.

## Step 3 — Update main
- Run: `git checkout main`
- Run: `git pull origin main --no-rebase`
- **If conflict:** Follow Conflict Resolution in copilot-instructions. After resolving: `git add -A && git merge --continue`
- Tell them: "✅ Got the latest production code."

## Step 4 — Update devhandoff from main
- Run: `git checkout devhandoff`
- Run: `git pull origin devhandoff --no-rebase`
- Run: `git rebase origin/main`
- **If conflict:**
  - List files: `git diff --name-only --diff-filter=U`
  - For each: read both sides, explain in plain words, ask them to confirm before applying
  - `git add <file>` then `git rebase --continue`
  - Log: `echo "[timestamp] [git-sync] CONFLICT: <file> resolved by <action>" >> git-auto.log`
- Tell them: "✅ The dev handoff is up to date with production."

## Step 5 — Rebase design branch on devhandoff
- Run: `git checkout <DESIGN_BRANCH>`
- Run: `git rebase origin/devhandoff`
- **If conflict:**
  - List files: `git diff --name-only --diff-filter=U`
  - For each conflicting file:
    1. Read the file to understand both sides
    2. Say: "Your change was [X]. The dev team's change was [Y]."
    3. For small conflicts (CSS vars, spacing, config) — offer to fix it directly, ask: "Does that look right?"
    4. Apply their confirmed choice, then: `git add <file>`
  - Run: `git rebase --continue`
  - Repeat until clean
- Tell them: "✅ Your workspace now has everything — your changes sit on top of the very latest code."

## Step 6 — Restore in-progress work
- If `STASHED=true`:
  - Run: `git stash pop`
  - If stash pop conflicts, resolve same way, then `git add -A`
  - Tell them: "📦 Your in-progress work is back."

## Step 7 — UI Recheck
Always end with:
> "✅ Sync complete! Before you keep working, please do a quick visual check:
> - Open your design / preview in the browser
> - Make sure your section still looks correct
> - Make sure nothing unexpected appeared from another designer's feature
>
> Let me know if anything looks off!"

## Undo
If anything goes wrong and they want to cancel:
- `git rebase --abort`
- `git checkout <DESIGN_BRANCH>`
- If stashed: `git stash pop`
- Tell them: "Everything is back to how it was before we started."
