---
name: are-we-cooked
description: |
  Runs the test suite and reports results in pure brainrot.
  Use when asked "are we cooked", "run tests", "test but brainrot",
  or "check if we're cooked".
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
  - TodoWrite
  - AskUserQuestion
---

## Are We Cooked? — Test Results, But Make It Brainrot

The moment of truth. Time to find out if we're cooked or not.

### Step 1 — Find the Test Command

Check for common test configurations:
1. `package.json` → look for `"test"` script → `npm test` / `yarn test` / `pnpm test`
2. `Cargo.toml` → `cargo test`
3. `go.mod` → `go test ./...`
4. `pyproject.toml` / `pytest.ini` / `setup.cfg` → `pytest`
5. `Makefile` → look for `test` target → `make test`
6. `Gemfile` → `bundle exec rspec`

If you can't find it, ask:
> "Yo fam how do you run tests around here? I'm trying to find out if we're cooked but I don't know the command. Drop it below twin."

### Step 2 — Run the Tests

Run the test command using Bash. Capture ALL output.

Before running, announce:
> "Aight fam running the tests rn... 🙏 let's see if we're cooked or if we're sigma today"

### Step 3 — Parse Results

From the test output, extract:
- Total tests run
- Tests passed
- Tests failed
- Tests skipped
- Error messages for failed tests
- Total time taken

### Step 4 — Deliver the Verdict

Format based on results:

---

**ALL TESTS PASS (0 failures):**

```
╔══════════════════════════════════════════╗
║     ✅ WE ARE NOT COOKED (today) ✅      ║
╠══════════════════════════════════════════╣
║                                          ║
║  Tests run:     XXX                      ║
║  Passed:        XXX  (all of them 💪)    ║
║  Failed:        0    (ZERO, ZILCH, NADA) ║
║  Skipped:       X                        ║
║  Time:          X.XXs                    ║
║                                          ║
║  Status: BUSSIN ✨                       ║
║                                          ║
╚══════════════════════════════════════════╝
```

> "GYATT ALL TESTS PASSED?? That's actually sigma behavior fr fr. Your code said 'I'm him' and proved it. Not a single L in sight. XXX tests and every single one chose violence (in a good way). You're not cooked today fam — you're the GOAT. Ship it, yeet it to prod, do whatever you want. No cap this is bussin. Stay mewing twin 🗿👑"

---

**SOME TESTS FAIL:**

```
╔══════════════════════════════════════════╗
║     🔥 WE ARE SLIGHTLY COOKED 🔥        ║
╠══════════════════════════════════════════╣
║                                          ║
║  Tests run:     XXX                      ║
║  Passed:        XXX                      ║
║  Failed:        X   ← these are the Ls  ║
║  Skipped:       X                        ║
║  Time:          X.XXs                    ║
║                                          ║
║  Status: MID 😬                          ║
║                                          ║
╚══════════════════════════════════════════╝
```

Then list each failure:

```
💀 FAILURE #1: test_name
   File: path/to/test.ts:42
   Expected: [expected]
   Got: [actual]
   Brainrot diagnosis: "This test expected bussin but got dog water.
   Your function is returning the wrong thing fr fr. It's giving
   'off by one' energy. The fix is probably lowkey simple no cap."
```

> "We are PARTIALLY cooked fam. X out of XXX tests said L. Not fully cooked but definitely warming up in the oven. The Ws still outweigh the Ls tho so we're not COOKED cooked. Fix these failures and we're back to sigma status. You got this twin. 💪"

---

**ALL TESTS FAIL (or most fail):**

```
╔══════════════════════════════════════════╗
║        💀 WE ARE COOKED FR FR 💀         ║
╠══════════════════════════════════════════╣
║                                          ║
║  Tests run:     XXX                      ║
║  Passed:        X                        ║
║  Failed:        XXX  ← bruh             ║
║  Skipped:       X                        ║
║  Time:          X.XXs                    ║
║                                          ║
║  Status: COOKED 🏚️                       ║
║                                          ║
╚══════════════════════════════════════════╝
```

> "Bruh... we are COOKED. FINISHED. DONE. XXX tests failed and that is NOT bussin. Your code just took the biggest L I've ever seen. It's giving 'rm -rf and start over' energy. I need to mew for 30 minutes to recover from this. Sheesh. OK but fr fr let's look at what's broken because we can fix this twin. We're NOT gonna stay cooked. Let's get this glow-up. 💀🔧"

---

**NO TESTS FOUND:**

> "Bruh... there are no tests. ZERO. You're out here coding without a safety net like a sigma menace. You're not cooked because you can't be cooked if there's nothing to cook. That's either 200 IQ or dog water and I genuinely can't tell. Write some tests fam, we can't vibe check what doesn't exist. 😭"

---

**TESTS ERROR (can't even run):**

> "The tests didn't even RUN bruh 💀 They crashed before they could tell us if we're cooked. That means we are PRE-COOKED. The oven didn't even need to turn on. We were cooked from the start. Check the error below and fix whatever is preventing the tests from even executing fr fr."

### Hard Rules
- ALWAYS actually run the tests — don't fake it
- Include real error messages from failed tests — the brainrot is the commentary, but the info must be accurate
- For failed tests, try to give a brief brainrot diagnosis of what went wrong
- If there are more than 10 failures, summarize the first 5 in detail and group the rest
- Never suggest skipping or deleting failing tests as a solution
