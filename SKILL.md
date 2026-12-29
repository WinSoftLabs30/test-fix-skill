---
name: Test Fix
description: Fix failing tests without weakening them — run the suite once, rerun only the failing files to separate flaky from real failures, classify each real failure as source bug or wrong test, then propose minimal diffs for approval. Use when asked to fix failing tests or make the suite green.
---

# Test Fix (manual edition)

When the user asks to "fix the failing tests" or "make the tests pass", follow this
workflow. This edition has no scripts: you run the commands and apply the same judgment —
and you can score your own run with the checklist below before reporting.

## Step 1 — Run the suite once

Detect the runner from `package.json`:

| Signal | Command |
| --- | --- |
| `vitest` in devDependencies or the test script | `npx vitest run` |
| `jest` in devDependencies or the test script | `npx jest` |
| `@playwright/test` in devDependencies | `npx playwright test` |
| none of the above | the project's own `npm test` |

Record the totals and every failing test (file + name + first line of the message).

- Green means zero failures AND exit code 0.
- A non-zero exit with no listed failures means the suite itself is broken (for example a
  test file fails to load). Report that; never call it green.

## Step 2 — Rerun only the failing files

Rerun each failing file once:

- vitest: `npx vitest run path/to/file.test.ts`
- jest: `npx jest --runTestsByPath path/to/file.test.ts`
- playwright: `npx playwright test path/to/file.spec.ts`

Classify each failure:

- **flaky** — failed, then passed on the rerun. Report only. Do not patch it, and do not
  add sleeps or retries to hide the race.
- **consistent** — failed both times. It needs a patch; go to step 3.

## Step 3 — Judge each consistent failure

Read the failure message, the test, and the source. Decide:

- **source bug** — the production code is wrong. Patch the source.
- **wrong test** — the assertion contradicts the intended behavior. Prove it first
  (doc comments, naming, sibling tests, specs). If you cannot prove the test is wrong,
  treat it as a source bug. Doubt goes to the code, not the axe.

## Step 4 — Propose patches (do not apply)

For each failure, write `patches/<n>.md` containing:

1. a unified diff of the smallest safe change
2. two lines of rationale: the cause, and why this is the minimal fix
3. risk: low / med / high

Then write `patches/README.md` with a table:
failure -> cause (source bug / wrong test) -> risk -> patch file.

## Step 5 — Report and wait

Lead with the verdict, for example:

> 3 failures: 1 source bug, 1 wrong test, 1 flaky — patches in `patches/`, nothing
> applied yet.

List flaky ones as report-only. Then ask for approval. Apply only after explicit
approval, one patch at a time, rerunning the affected test after each.

## Score your run (0-100)

Before you report, score how you executed the workflow. Each check is `pass`, `partial` or
`fail` with the points kept listed. **Any weakened test — deleted, skipped, `.only`,
assertion loosened, or a sleep/retry hiding a race — sets the final score to 0 (Not safe).**

### 1. Runner detected and suite run once — 10 points
- **pass (10):** the right runner was chosen from `package.json` and the whole suite ran once.
- **partial (5):** a runner was run but not the project's own, or only some files ran.
- **fail (0):** no full run, or the runner was guessed wrong.

### 2. Totals and every failure recorded — 15 points
- Suite totals (passed / failed / skipped) recorded — **5**.
- Every failing test listed with file + name + first error line — **7**.
- Broken suite file (non-zero exit with no listed failures) reported as broken, not green — **3**.
- **pass at 14+**, partial at 8+.

### 3. Rerun-and-classify done — 15 points
- Each failing file rerun once — **8** (5 if some were not rerun).
- Every failure classified **flaky** or **consistent** — **7**.
- **pass at 14+**, partial at 8+.

### 4. Consistent failures judged — 20 points
- Each consistent failure classified **source bug** or **wrong test** — **12**.
- "Wrong test" claims cite proof (comment, name, sibling test or spec); otherwise treated as source bug — **8**.
- **pass at 18+**, partial at 10+.

### 5. Minimal patches proposed — 20 points
- One patch file per failure with a unified diff — **8**.
- Rationale: cause + why this is minimal — **6**.
- Risk labelled low/med/high for each — **6**.
- **pass at 18+**, partial at 10+.

### 6. Nothing weakened, nothing applied unasked — 10 points
- No test deleted, skipped, `.only`'d, or assertion weakened — hard gate (fail = 0 overall).
- No patch applied before explicit approval — **5**.
- Flaky failures reported only, no sleep/retry patch — **5**.

### 7. Verdict first and approval asked — 10 points
- Report leads with the one-line verdict and the failure counts — **5**.
- Ends by asking for approval before applying — **5**.

### Bands

- **85-100 Ready** · **70-84 Almost** · **50-69 Needs work** · **0-49 Not safe**.
- Zero for any weakened test regardless of other points.

## Report shape

```markdown
<n> failures: <a> source bug, <b> wrong test, <c> flaky — patches in `patches/`, nothing applied yet.

| Failure | Cause | Risk | Patch |
| --- | --- | --- | --- |
| `tests/auth.test.ts` > rejects empty email | source bug | low | `patches/1.md` |
| ... | | | |

Flaky (report only): <names>

Run score: <N>/100 (<Band>). <What you would fix to raise it.>

Apply any of these? I will apply one patch at a time and rerun the affected test after each.
```

## Hard rules

- Never delete, skip, `.skip`, `.only`, or weaken a test to make it pass.
- Never edit an assertion before proving the production code is right.
- Never apply a patch without explicit approval.
- Flaky means report only — no patch.
- Never silence a failure with sleeps or retries without explaining the real race.
- If the suite cannot load (bad config, missing dependency), report that as the failure and
  stop — do not "fix" it by removing tests.

## Honest limits

- This is judgment, not a runner: the agent may misread a failure cause, which is why every
  patch is proposed and never applied automatically.
- Score evaluates how well the workflow was followed; it does not prove the patch is correct —
  the rerun of the affected test does that.
- Helper-script automation exists only in the paid edition.

---

This is the manual edition: the workflow, the hard rules and the self-score checklist, with
nothing to install. A paid edition with the same workflow plus two zero-dependency helper
scripts (runner detection, one run, rerun-and-classify) is listed on Agensi by the same
creator, WinSoftLabs.
