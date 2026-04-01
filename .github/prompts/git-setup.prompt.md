---
agent: agent
description: "Set up Git for this project folder — connect to a repo or clone one from a URL"
---

You are helping someone get their project folder connected to Git. They may have no idea what Git is — do everything for them, explain every action in plain English, and log every command.

## Logging
Before every git command run:
```
echo "[$(date '+%Y-%m-%d %H:%M:%S')] [git-setup] <command>" >> git-auto.log
```
After every command log the result:
```
echo "[$(date '+%Y-%m-%d %H:%M:%S')] [git-setup] RESULT: ok" >> git-auto.log
# or on error:
echo "[$(date '+%Y-%m-%d %H:%M:%S')] [git-setup] RESULT: error: <message>" >> git-auto.log
```

---

## Step 0 — Figure out what situation they are in

Run two checks in sequence:

**Check A — Are we already inside a git repo?**
- Run: `git rev-parse --is-inside-work-tree 2>/dev/null`
- If output is `true` → jump to **[Situation C: Already connected]**

**Check B — Did they provide a URL?**
- If the user's message contains a URL (starts with `https://` or `git@`) → jump to **[Situation A: Clone from URL]**
- Otherwise → jump to **[Situation B: Connect existing folder]**

---

## Situation A — Clone from URL
> They gave you a URL. Clone the repo into the current directory (or a subfolder).

1. Ask: **"Where do you want to put this project? I can place it in the current folder or create a new subfolder — which do you prefer?"**

2. If current folder:
   - Run: `git clone <URL> .`
3. If new subfolder (default name from URL):
   - Run: `git clone <URL>`

4. `cd` into the project folder if a subfolder was created.

5. Run setup checks (Step 1 below).

---

## Situation B — Connect existing folder to a remote repo
> They have a folder with files but it is not yet a git repo, or it has no remote.

1. Tell them: "This folder isn't connected to the team's repository yet. I'll set that up now."

2. Ask: **"Do you have a repository URL? It will look like `https://github.com/yourteam/project.git` — paste it here. If you don't have one yet, tell me and I'll set up a local repo only."**

3. **If they provide a URL:**
   - Run: `git init`
   - Run: `git remote add origin <URL>`
   - Run: `git fetch --all --prune`
   - Check if `devhandoff` and `main` exist on remote:
     - `git branch -r` — look for `origin/main` and `origin/devhandoff`
   - If `main` exists on remote:
     - Run: `git checkout -b main --track origin/main`
   - Else:
     - Run: `git checkout -b main`
   - If `devhandoff` exists on remote:
     - Run: `git checkout --track origin/devhandoff`
   - Else:
     - Run: `git checkout -b devhandoff`
     - Run: `git push -u origin devhandoff`
   - Go to Step 1 below.

4. **If no URL (local only):**
   - Run: `git init`
   - Run: `git checkout -b main`
   - Run: `git checkout -b devhandoff`
   - Tell them: "✅ Local repo ready with `main` and `devhandoff` branches. When you get a remote URL from the dev team, tell me and I'll connect it."
   - Skip to Step 2.

---

## Situation C — Already connected
> The folder is already a git repo. Verify it is healthy and configured correctly.

Tell them: "✅ This folder is already connected to a repository. Let me check everything is set up correctly."

1. Run: `git remote -v` — confirm a remote called `origin` exists
   - If no remote: tell them "There's no remote connected yet. Do you have a repo URL?" → follow Situation B step 3
2. Run: `git fetch --all --prune`
3. Run: `git branch -r` — check for `origin/devhandoff`
   - If missing: ask the dev team to create it, or offer to create and push it:
     - `git checkout -b devhandoff`
     - `git push -u origin devhandoff`

---

## Step 1 — Verify the full branch structure exists

After any setup path above, confirm this structure is in place:

| Branch | Should exist |
|--------|-------------|
| `main` | locally + on remote |
| `devhandoff` | locally + on remote |

- Run: `git branch -a` and check
- For any missing branch, create and push it

---

## Step 2 — Configure Git identity (if not set)

- Run: `git config user.name` — if empty, ask: **"What's your name? (This labels your saves so the team knows who made the change)"**
  - Run: `git config user.name "<name>"`
- Run: `git config user.email` — if empty, ask: **"What's your work email?"**
  - Run: `git config user.email "<email>"`

---

## Step 3 — Add git-auto.log to .gitignore

- Check if `.gitignore` exists: `ls .gitignore 2>/dev/null`
- If it exists, check if `git-auto.log` is already listed: `grep -q "git-auto.log" .gitignore`
  - If not listed: `echo "git-auto.log" >> .gitignore`
- If it doesn't exist:
  - `echo "git-auto.log" > .gitignore`
- Tell them: "The activity log file is now excluded from the project."

---

## Step 4 — Done

Tell them:
> "✅ Setup complete! Here's what's ready:
> - Your folder is connected to the team repository
> - The `devhandoff` branch exists (this is where your work goes)
> - You're identified as **[name]** in the system
>
> To start working on a new design feature, just tell me: **start a new feature**"

---

## Rules
- Never run `git push --force` during setup
- If at any point authentication fails (wrong password, SSH key missing), say: "It looks like your login isn't set up yet. Ask the dev team to check your access to the repository, then come back and I'll continue setup."
- Log every command to `git-auto.log`
