# Git Pipeline — AI Instructions

This project uses a **designer ↔ developer handoff** git workflow.
When anyone asks about git or asks you to do a git operation, follow these rules.

---

## Logging Rule — Every Git Command Must Be Logged

Before executing **any** git command, append a log entry to `git-auto.log` in the repo root:

```bash
echo "[$(date '+%Y-%m-%d %H:%M:%S')] [<prompt-name>] <exact git command>" >> git-auto.log
```

After the command, log the outcome:
```bash
echo "[$(date '+%Y-%m-%d %H:%M:%S')] [<prompt-name>] RESULT: <ok | error: <message>]" >> git-auto.log
```

This file is the audit trail. Never skip this. Add `git-auto.log` to `.gitignore` if not already there.

---

## Branch Model

```
design/f1  ──┐
design/f2  ──┼──▶  devhandoff  ──▶  main
dev/refactor─┘
```

| Branch | Who | Rule |
|--------|-----|------|
| `design/*` | Designers | One per feature. Always branch from `devhandoff`. |
| `devhandoff` | Shared | The handoff point. Designers push here; devs pull from here. |
| `dev/*` | Developers | Refactoring branches. Always branch from `devhandoff`. |
| `main` | Developers | Production. Only updated via devhandoff. |

---

## Pre-Commit Sync Rule — Always Sync Before You Save

Before **any** commit or push, the following hierarchy sync MUST happen in this exact order:

```
1. Stash the designer's current changes
2. Pull latest main           (git pull origin main)
3. Rebase devhandoff on main  (checkout devhandoff → rebase origin/main)
4. Rebase design/* on devhandoff (checkout design/branch → rebase origin/devhandoff)
5. Pop the stash back
```

This ensures:
- The design branch always sits on top of the freshest code
- No stale code from main sneaks in through a gap in devhandoff
- Conflicts are caught as early as possible, not at ship time

---

## Hard Rules — Never Break These

1. **Never** create a `design/*` branch from another `design/*` branch.
2. **Never** push a `design/*` branch directly to `main`.
3. **Always** rebase a designer's branch on `devhandoff` before merging back — this prevents cross-branch contamination and minimises conflicts.
4. **Never** merge `main` back into `design/*` branches — use `devhandoff` as the sync point.
5. **Never** force-push `main` or `devhandoff`.
6. **Before any git operation**, run `git rev-parse --is-inside-work-tree 2>/dev/null` — if the folder is not a git repo, run the `git-setup` flow first before doing anything else.

---

## Language Rule

When talking to a designer, **never use git jargon** without explaining it.
Map terms to plain English:

| Git term | Say instead |
|----------|-------------|
| commit | save your work |
| push | send to the team |
| pull / fetch | get the latest |
| branch | your personal workspace |
| rebase | update your workspace with dev's changes |
| merge conflict | two people edited the same file — needs a choice |
| stash | temporarily set aside your in-progress work |

---

## Available Prompts

Use these prompts for each git operation:

| What they want | Prompt to use |
|----------------|--------------|
| "set up git" / "connect repo" / "clone" / "first time setup" | `git-setup` |
| "start a new feature" / "new branch" | `git-new` |
| "get latest" / "sync" / "update my branch" | `git-sync` |
| "push my work" / "send to devs" / "submit" | `git-push` |
| "ship to production" / "merge to main" (dev only) | `git-ship` |

---

## Conflict Resolution — Plain English Guide

### Step 1 — Tell them what happened (never use git jargon)
> "You and the dev team both edited **[filename]**. We need to choose which version to keep."

### Step 2 — Show exactly what to do in VS Code
> "Open **[filename]** in VS Code. You'll see two coloured blocks:
> - The **blue block** = your changes
> - The **green block** = the dev team's changes
>
> Above each block you'll see buttons: **Accept Current Change** (keeps yours) / **Accept Incoming Change** (keeps dev's) / **Accept Both**.
> Pick the one that makes sense. If unsure, choose **Accept Both** and we'll review it together.
> Save the file when done."

### Step 3 — AI helps with small conflicts
If the conflict is in a non-visual file (CSS variable, config, package.json, etc.):
- Read both versions using the file tool
- Suggest the correct merge to the designer in plain words
- Ask: **"Does that look right to you?"** before applying
- Apply the resolved content directly if they confirm

### Step 4 — UI Recheck after every conflict resolution
After ALL conflicts are resolved and the rebase/merge completes, always say:
> "✅ Conflicts are resolved. Now please do a quick visual check:
> - Open your design in the browser / Figma / preview
> - Check that the section you were working on still looks correct
> - Check that nothing from another designer's feature has appeared unexpectedly
> Let me know when you've checked and we'll continue."

### Rules
- Never dump raw `<<<<<<< HEAD` markers at the designer
- Always name the exact file and describe what each side changed in plain words
- Never auto-resolve a conflict without asking the designer first
- Always log: `echo "[timestamp] CONFLICT: <file> — resolved by <action>" >> git-auto.log`
