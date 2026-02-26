# Git in 5 Commands

Everything you need to know to use Git from the command line, explained without jargon.

## Before You Start

### Install Git CLI auth (no SSH keys needed)

**Option A — Homebrew (macOS/Linux):**
```bash
brew install gh
```

**Option B — Direct download (any platform):**
Go to https://cli.github.com/ and download the installer for your OS.

**Then log in:**
```bash
gh auth login
```

It opens your browser, you log into GitHub, and you're done. That's it.

### Clone a repo to your computer

```bash
git clone https://github.com/your-org/your-repo.git
cd your-repo
```

Now you have the project on your machine. You're inside the folder. Everything below happens from here.

---

## The 5 Commands

### 1. `git status` — "What's going on?"

Run this anytime. It tells you:
- What branch you're on
- What files you changed
- What's ready to be saved

```bash
git status
```

Think of it as looking at your desk before you start cleaning. Nothing changes when you run it — it's just information.

**Run this constantly.** Before and after every other command. It's your safety net.

---

### 2. `git add` — "I want to include these changes"

You've edited some files. Now you pick which ones to save. This is called **staging**.

```bash
# Add one specific file
git add index.html

# Add a couple files
git add index.html styles.css

# Add everything you changed
git add .
```

**Analogy:** You're packing a box to ship. `git add` is putting items in the box. Nothing has been shipped yet.

**Tip:** Run `git status` after adding to confirm the right files are staged (they'll show in green).

---

### 3. `git commit` — "Save this snapshot"

Now you seal the box and label it. A commit is a saved snapshot of your changes with a short message describing what you did.

```bash
git commit -m "fix: update the header color to blue"
```

The `-m` flag lets you write your message inline. Keep it short and describe **what** you changed.

**Analogy:** This saves a checkpoint in your local copy. Nobody else can see it yet — it's still just on your computer.

**Common flow so far:**
```bash
git status              # see what changed
git add .               # stage everything
git status              # confirm it looks right
git commit -m "your message here"   # save the snapshot
```

---

### 4. `git push` — "Send my changes to GitHub"

Your commits are saved locally. Push sends them up to GitHub so others can see them.

```bash
git push
```

That's it. Your changes are now on GitHub.

**If you're on a new branch for the first time:**
```bash
git push -u origin your-branch-name
```

The `-u` sets up tracking so future pushes just need `git push`.

---

### 5. `git pull` — "Get the latest changes from GitHub"

Other people pushed changes. You want them on your computer.

```bash
git pull
```

**Do this before you start working each day.** It keeps you up to date and avoids conflicts later.

---

## Putting It All Together

Here's your daily workflow:

```bash
# Start of day — get latest changes
git pull

# Do your work... edit files, etc.

# Ready to save
git status                    # 1. What changed?
git add .                     # 2. Stage it
git commit -m "what I did"    # 3. Save it
git push                      # 4. Send to GitHub
```

That's the whole loop. Five commands, on repeat.

---

## Branches (Bonus)

Branches let you work without touching the main version.

```bash
# Create a new branch and switch to it
git checkout -b my-feature

# Do your work, add, commit, push as normal
git add .
git commit -m "add new feature"
git push -u origin my-feature

# When done, open a Pull Request on GitHub to merge it back
```

A branch is your own safe copy. The main version doesn't change until someone approves and merges your Pull Request.

**Switch between branches:**
```bash
git checkout main        # go to main branch
git checkout my-feature  # go back to your branch
```

---

## Quick Reference Card

| Command | What it does | When to use it |
|---------|-------------|----------------|
| `git status` | Shows what changed | Constantly |
| `git add .` | Stages your changes | After editing files |
| `git commit -m "msg"` | Saves a snapshot | After staging |
| `git push` | Sends to GitHub | After committing |
| `git pull` | Gets latest from GitHub | Start of day / before pushing |

---

## When Things Go Wrong

**"I committed but didn't mean to"**
```bash
git reset --soft HEAD~1
```
This undoes the last commit but keeps your changes. You can re-stage and re-commit.

**"I have merge conflicts"**
Don't panic. Git marks the conflicting lines in the file. Open the file, pick which version you want, remove the conflict markers (`<<<<`, `====`, `>>>>`), then add and commit.

**"I'm lost"**
```bash
git status
```
Always start here. It tells you exactly where you are and what state things are in.
