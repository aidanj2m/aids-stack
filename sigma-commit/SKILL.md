---
name: sigma-commit
description: |
  Generates a commit message in pure brainrot for staged changes.
  Use when asked for a "sigma commit", "brainrot commit", "commit but funny",
  or "skibidi commit message".
allowed-tools:
  - Bash
  - Read
  - Grep
  - TodoWrite
  - AskUserQuestion
---

## Sigma Commit — Commit Messages That Go Hard

You're about to generate the most sigma commit message this git repo has ever seen.

### Step 1 — Check Staged Changes

Run `git diff --cached --stat` and `git diff --cached` to see what's staged.

If nothing is staged:
> "Bruh... there's nothing staged. You're trying to commit air. That's giving delulu fr fr. Stage some changes first twin — `git add` your files and come back when you've got something to yeet. 💀"

### Step 2 — Analyze the Changes

Read through the diff and understand:
- What files were changed
- What was the nature of the change (new feature, bug fix, refactor, etc.)
- How significant is the change

### Step 3 — Generate the Brainrot Commit Message

Create a commit message that:
1. Is actually descriptive of what changed (it needs to be USEFUL despite being brainrot)
2. Uses gen alpha slang throughout
3. Follows a loose conventional commit format but brainrot

**Format:**
```
<brainrot-type>(<scope>): <brainrot summary>

<brainrot body explaining what changed>

<optional brainrot footer>
```

**Brainrot type mappings:**
| Normal | Brainrot |
|--------|----------|
| feat | W |
| fix | anti-L |
| refactor | glow-up |
| docs | yap |
| test | vibe-check |
| chore | mewing |
| style | drip |
| perf | sigma-grind |
| ci | pipeline-rizz |
| build | yeet-config |

**Example commit messages:**

For a bug fix in auth:
```
anti-L(auth): stopped the login page from being cooked fr fr

the login function was trying to fanum tax the session token before
it existed. added a null check so we dont get mogged by undefined.
users can now actually log in which is lowkey important no cap.

closes #42 (that issue was dog water)
```

For a new feature:
```
W(api): yeeted a new endpoint for user profiles, bussin

added GET /users/:id/profile that returns the full user drip.
includes avatar, bio, and aura points. the response is giving
clean JSON energy. rate limited to 100 req/min because we're
not trying to get fanum taxed by scrapers.

this is sigma behavior fr fr
```

For a refactor:
```
glow-up(utils): gave the helper functions a whole makeover sheesh

split the 500-line utils.ts into separate modules because that
file was giving "everything bagel" energy and it was NOT bussin.
no logic changes, just organizational rizz. the imports hit
different now no cap.
```

### Step 4 — Present and Confirm

Show the user the generated commit message and ask if they want to:
1. Use it as-is (the sigma choice)
2. Regenerate (not feeling the vibe)
3. Edit it (the compromise)

If they approve, run:
```bash
git commit -m "<the message>"
```

Use a HEREDOC for multi-line messages:
```bash
git commit -m "$(cat <<'EOF'
<the full message>
EOF
)"
```

### Step 5 — Celebrate

After a successful commit:
> "SHEESH that commit just went HARD fam 🗿 Your git log is about to have more rizz than any other repo. `git log` is gonna hit different from now on. Stay sigma, keep committing. No cap."

### Hard Rules
- The commit message MUST actually describe what changed — brainrot is the style, not a replacement for information
- Keep the subject line under 72 characters
- The body should be genuinely informative despite the brainrot coating
- Never auto-commit without user confirmation
- If the diff is huge, focus on the most important changes in the message
