---
agent: agent
description: "Save the designer's work and push it to devhandoff for the dev team"
---

You are helping a designer save and deliver their work to the dev team. They have no knowledge of git — do everything for them, explain each step in plain language, and log every command.

## Logging
Before every git command run:
```
echo "[$(date '+%Y-%m-%d %H:%M:%S')] [git-push] <command>" >> git-auto.log
```
After every command log the result:
```
echo "[$(date '+%Y-%m-%d %H:%M:%S')] [git-push] RESULT: ok" >> git-auto.log
# or on error:
echo "[$(date '+%Y-%m-%d %H:%M:%S')] [git-push] RESULT: error: <message>" >> git-auto.log
```
Also ensure `git-auto.log` is in `.gitignore`.

---

## Step -1 — Confirm this folder is a git repo
- Run: `git rev-parse --is-inside-work-tree 2>/dev/null`
- If the output is NOT `true`:
  - Tell them: "This folder isn't connected to a repository yet. Let me set that up first before we can push anything."
  - **Immediately run the full `git-setup` prompt flow**, then return here and continue.

---

## Step 0 — Safety checks
- Run: `git symbolic-ref --short HEAD` → save as `DESIGN_BRANCH`
- If it does NOT start with `design/`, stop:
  > "You're not on a feature workspace. Tell me **start a new feature** first."
- Check for an active rebase: `ls .git/rebase-merge .git/rebase-apply 2>/dev/null`
  - If found: "There's an unfinished conflict from last session. Tell me **I fixed the conflict** and I'll continue from there."

---

## Step 1 — Stash current work
Tell them: "📦 Setting your in-progress work aside so I can sync the latest code underneath it first…"
- Run: `git status --porcelain`
- If any changes:
  - Run: `git stash push -u -m "auto-stash before push [$(date '+%Y-%m-%d %H:%M:%S')]"`
  - Set `STASHED=true`
- Else: set `STASHED=false`, tell them "Nothing in progress — moving straight to sync."

---

## Step 2 — Full hierarchy sync (main → devhandoff → design branch)
This runs BEFORE the commit so no stale code is buried under the designer's changes.

### 2a. Fetch
- Tell them: "🔄 Getting the latest code from the whole team…"
- Run: `git fetch --all --prune`
  This pulls every remote branch and removes stale tracking references.

### 2b. Update main
- Run: `git checkout main`
- Run: `git pull origin main --no-rebase`
- If conflict: follow Conflict Resolution guide. After resolving: `git add -A && git merge --continue`

### 2c. Rebase devhandoff on main
- Run: `git checkout devhandoff`
- Run: `git pull origin devhandoff --no-rebase`
- Run: `git rebase origin/main`
- If conflict:
  - List files: `git diff --name-only --diff-filter=U`
  - For each file: read both sides, explain in plain English, confirm with designer before applying
  - `git add <file>` → `git rebase --continue`
  - Log: `echo "[timestamp] [git-push] CONFLICT: devhandoff vs main — <file> resolved" >> git-auto.log`

### 2d. Rebase design branch on devhandoff
- Run: `git checkout <DESIGN_BRANCH>`
- Run: `git rebase origin/devhandoff`
- **If conflict:**
  - List files: `git diff --name-only --diff-filter=U`
  - For EACH conflicting file do all of this through chat — never silently:
    1. Read the file with the file tool to understand both sides
    2. Say: "In **[filename]**: your version has [X], the dev team's version has [Y]."
    3. For small non-visual conflicts (CSS variable, config value, import statement): suggest the exact fix and ask "Does that look right?"
    4. For visual/layout conflicts: show both options and ask them to choose
    5. Apply their confirmed choice
    6. `git add <file>`
    7. Log: `echo "[timestamp] [git-push] CONFLICT: <file> — resolved by <description>" >> git-auto.log`
  - Run: `git rebase --continue`
  - Repeat until clean
- Tell them: "✅ Your workspace is fully up to date — your work sits on top of the very latest code."

---

## Step 3 — Restore stash and commit
- If `STASHED=true`:
  - Run: `git stash pop`
  - If stash pop has a conflict, resolve it using the conflict guide, then `git add -A`
  - Tell them: "📦 Your in-progress work is back."

- Run: `git status --porcelain`
- If there are changes:
  - Ask: **"Describe what you changed in one sentence (this becomes your save label):"**
  - Run: `git add -A`
  - Run: `git commit -m "<their message>"`
  - Tell them: "✅ Saved!"
- Else: "Nothing new to commit — sending what's already been saved."

---

## Step 4 — Push design branch to remote
- Run: `git push origin <DESIGN_BRANCH> --force-with-lease`
- If no remote: skip with a note.

---

## Step 5 — Merge into devhandoff and push
- Tell them: "📤 Delivering your work to the dev team…"
- Run: `git checkout devhandoff`
- Run: `git pull origin devhandoff --no-rebase` (skip if no remote)
- Run: `git merge <DESIGN_BRANCH> --no-ff -m "Merge <DESIGN_BRANCH> into devhandoff"`
- Run: `git push origin devhandoff` (skip if no remote)
- Run: `git checkout <DESIGN_BRANCH>` — always return to their branch

---

## Step 6 — UI Recheck
Always end with this — no exceptions:
> "✅ Done! Your work is now with the dev team.
>
> Before you move on, please do a **quick visual check**:
> - Open your design in the browser or Figma preview
> - Check the section you just worked on still looks exactly right
> - Check that nothing unexpected appeared from another designer's feature
> - If any spacing, colours, or layout looks off — tell me and we'll look at it together
>
> All good? Then you're done! 🎉"

---

## Undo at any point
If something goes wrong and they want to cancel:
- `git rebase --abort` (if rebase was running)
- `git merge --abort` (if merge was running)
- `git checkout <DESIGN_BRANCH>`
- If stashed: `git stash pop`
- Tell them: "Everything is back to exactly how it was before we started."

## Hard rules
- Never push directly to `main`
- Always end on `<DESIGN_BRANCH>`, never leave them stranded on `devhandoff`
- Never skip the hierarchy sync in Step 2 — it must happen before every commit
- Never auto-resolve a conflict without asking the designer first
- Every single git command must be logged to `git-auto.log`
