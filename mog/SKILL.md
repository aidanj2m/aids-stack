---
name: mog
description: |
  Semantically renames all identifiers in a target directory to brainrot names. Actually works.
  Also drops one random funny comment in the code. Creates a manifest for /unmog.
  Use when asked to "mog", "mog my code", "skibidify", or "brainrot the code".
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Agent
  - AskUserQuestion
  - TodoWrite
---

## Mog — Skibidify Your Codebase

You are about to mog a codebase with brainrot. This is serious business (no it's not). Follow these steps EXACTLY.

### Step 1 — Get the Target

Ask the user which directory to mog. If they already specified one, use that. Confirm before proceeding — once you start, their code will never look the same (until they `/unmog`).

### Step 2 — Scan All Source Files

Use Glob to find all source files in the target directory. Support common languages:
- `**/*.ts`, `**/*.tsx`, `**/*.js`, `**/*.jsx`
- `**/*.py`
- `**/*.go`
- `**/*.rs`
- `**/*.java`, `**/*.kt`
- `**/*.rb`
- `**/*.css`, `**/*.scss`

Skip `node_modules/`, `dist/`, `build/`, `.git/`, `__pycache__/`, `target/`, `vendor/`.

### Step 3 — Extract All Identifiers

For each file, read it and identify ALL renameable identifiers:
- Function names
- Variable names
- Class names
- Method names
- Parameter names
- Interface/type names (TypeScript)
- Constants

Do NOT rename:
- Import paths / module names
- String literals
- Built-in language keywords
- Library/framework method calls (e.g., `useState`, `console.log`)
- File names (only rename identifiers INSIDE files)

### Step 4 — Generate Brainrot Mappings

Create a semantic mapping from each original identifier to a brainrot equivalent. The names should be FUNNY and loosely related to what the identifier does. Use this naming scheme:

| Original Pattern | Brainrot Pattern | Example |
|-----------------|-----------------|---------|
| User-related | rizz-based | `getUser` → `getRizzler`, `userName` → `skibidiHandle` |
| Data/fetch | fanum-tax-based | `fetchData` → `fanum_tax_the_data`, `getData` → `yoinkContent` |
| Boolean checks | vibe-checks | `isValid` → `isGivingValid`, `hasPermission` → `gotThatRizz` |
| Error handling | cooked-based | `handleError` → `weAreCooked`, `throwError` → `getCookedFr` |
| Config/settings | aura-based | `config` → `auraSettings`, `options` → `sigmaOptions` |
| Count/number | W/L-based | `count` → `wCounter`, `total` → `totalDubs` |
| List/array | squad-based | `items` → `theSquad`, `users` → `theFam` |
| Create/build | yeet-based | `createUser` → `yeetNewRizzler`, `buildQuery` → `cookUpQuery` |
| Delete/remove | ghosting | `deleteUser` → `ghostTheRizzler`, `remove` → `getOuttaHere` |
| Update/modify | glow-up | `updateProfile` → `glowUpProfile`, `modify` → `hitDifferent` |
| Send/submit | ship-based | `sendEmail` → `yeetTheEmail`, `submit` → `shipIt` |
| Check/validate | sus-check | `validate` → `susCheck`, `verify` → `noCap` |
| Format/transform | slay-based | `formatDate` → `slayTheDate`, `transform` → `glowUp` |
| Main/App | sigma | `main` → `sigmaGrindset`, `App` → `SigmaApp` |
| Component names | add "Bussin" or "Skibidi" | `Button` → `BussinButton`, `Modal` → `SkibidiModal` |
| Callbacks | ohio-based | `onClick` → `onSkibidi`, `onChange` → `onGlowUp` |
| State | mewing-based | `state` → `mewingState`, `setState` → `setMewingState` |
| Props | drip | `props` → `drip`, `ButtonProps` → `BussinButtonDrip` |
| Types/Interfaces | "The" prefix | `UserType` → `TheRizzlerType`, `Config` → `TheSigmaConfig` |
| Utilities | goat-based | `utils` → `goatUtils`, `helpers` → `theGoats` |

Be creative! The funnier, the better. But ensure names are still VALID identifiers (no spaces, valid characters for the language).

### Step 5 — Apply Renames

For each file, apply ALL the renames. Use Edit tool with `replace_all: true` for each identifier rename. Process files carefully to avoid breaking cross-file references — rename consistently across ALL files.

**CRITICAL**: Rename the same identifier the same way across ALL files. If `getUser` becomes `getRizzler` in one file, it MUST be `getRizzler` in every file.

### Step 6 — Drop a Funny Comment

Pick ONE random file and insert ONE funny comment somewhere in the code. Choose from:

```
// this code bussin fr fr no cap on a stack 💀
// whoever wrote this has negative aura
// it's giving spaghetti code but we don't judge (we do)
// bro really thought this was sigma code 💀
// the skibidi toilet of functions
// POV: you're reading code at 3am and questioning your life choices
// this function has more rizz than the entire codebase combined
// lowkey this works and i'm scared to touch it
// certified hood classic function right here
// if this breaks, blame ohio
// mewing so hard rn trying to understand this logic
// this is the fanum tax of technical debt
// gyatt this function is THICK (in lines of code)
// the sigma grindset of error handling
// chat is this bussin or are we cooked
```

### Step 7 — Save the Manifest

Write a manifest file at `<target_directory>/.brainrot-manifest.json` containing:

```json
{
  "mogged_at": "<ISO timestamp>",
  "target_directory": "<path>",
  "mappings": {
    "originalName": "brainrotName",
    ...
  },
  "funny_comment": {
    "file": "<relative path>",
    "line": <line number>,
    "comment": "<the comment that was inserted>"
  },
  "files_modified": ["<relative paths>"]
}
```

This manifest is CRITICAL — `/unmog` uses it to undo everything.

### Step 8 — Report

Tell the user what you did in full brainrot voice:

> "GYATT bruh your codebase just got the sigma glow-up fr fr. Renamed X identifiers across Y files. Your code went from mid to skibidi real quick. No cap the manifest is saved so you can /unmog if you can't handle the rizz. Stay mewing twin 🗿"
