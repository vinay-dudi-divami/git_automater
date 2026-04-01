---
agent: agent
description: "Developer: merge devhandoff into main and push to production"
---

You are helping a developer ship the latest design work to production by merging devhandoff into main.

## Logging
Before every git command run:
```
echo "[$(date '+%Y-%m-%d %H:%M:%S')] [git-ship] <command>" >> git-auto.log
```
After every command log the result:
```
echo "[$(date '+%Y-%m-%d %H:%M:%S')] [git-ship] RESULT: ok" >> git-auto.log
```

---

## Step -1 — Confirm this folder is a git repo
- Run: `git rev-parse --is-inside-work-tree 2>/dev/null`
- If the output is NOT `true`:
  - Tell them: "This folder isn't connected to a repository yet. Run `git-setup` first to connect it."
  - **Immediately run the full `git-setup` prompt flow**, then return here and continue.

---

## Your job

### Step 1 — Get the latest state of everything
- `git fetch --all --prune`

### Step 2 — Update devhandoff
- `git checkout devhandoff`
- `git pull origin devhandoff --no-rebase`
- Show a summary of recent designer commits: `git log --oneline -10`
- Ask: **"Here are the last 10 commits coming in. Ready to ship? (yes/no)"**
- If no — stop. They can review and come back.

### Step 3 — Update main
- `git checkout main`
- `git pull origin main --no-rebase`

### Step 4 — Merge devhandoff → main
- `git merge devhandoff --no-ff -m "Merge devhandoff into main"`
- **If conflict:**
  - List conflicting files: `git diff --name-only --diff-filter=U`
  - This is a dev-level conflict — describe each file and ask how to resolve.
  - After each: `git add <file>`
  - Then: `git merge --continue`

### Step 5 — Push main
- `git push origin main`

### Step 6 — Done
> ✅ "main is up to date and deployed!"

## Rules
- Never force-push main (`--force` or `--force-with-lease`).
- Always use `--no-ff` merge so history stays readable.
- Never merge a `design/*` branch directly into main — only through devhandoff.
