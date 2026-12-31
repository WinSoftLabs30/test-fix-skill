# Test Fix — fix failing tests without cheating

[![skills.sh](https://skills.sh/b/WinSoftLabs30/test-fix-skill)](https://skills.sh/WinSoftLabs30/test-fix-skill)

When an AI agent is asked to fix failing tests, the default behavior is an eager intern:
it edits the test to match the broken code, deletes the flaky test, or changes five files
for a one-line bug — and calls it "fixed". This skill turns that into a careful senior dev.

## What it does

1. Runs the suite once and records every failing test.
2. Catches broken test files: a suite that fails to load is reported as a failure, never
   as green.
3. Reruns only the failing files to separate **flaky** (failed, then passed) from
   **consistent** (real failures).
4. Judges each consistent failure: **source bug** or **wrong test** (doubt goes to the
   code).
5. Proposes the smallest patch per failure as a diff in `patches/`, with cause and risk.
6. Waits for approval — it never applies anything on its own. Flaky means report only.
7. Scores its own run 0-100 against a checklist (runner, rerun, judgment, patch quality,
   no weakened tests) and names the band: Ready / Almost / Needs work / Not safe.

Hard rules baked in: never delete, skip or weaken a test; never edit an assertion before
proving the source is wrong; never apply without explicit approval. Any weakened test sets
the run score to 0.

## Scoring your run

| Check | Points |
| --- | ---: |
| Runner detected and suite run once | 10 |
| Totals and every failure recorded | 15 |
| Rerun-and-classify done | 15 |
| Consistent failures judged (source bug vs wrong test) | 20 |
| Minimal patches proposed (diff, rationale, risk) | 20 |
| Nothing weakened, nothing applied unasked | 10 |
| Verdict first and approval asked | 10 |

Bands: 85-100 Ready, 70-84 Almost, 50-69 Needs work, under 50 Not safe.

## Install

```
npx skills add WinSoftLabs30/test-fix-skill
```

Copy `SKILL.md` into your agent's skills folder (for example
`.opencode/skills/test-fix/` or `.claude/skills/test-fix/`), or install it from the Agensi
listing. No build step, no dependencies, any agent that reads `SKILL.md`.

## Use

Ask your agent: **"fix the failing tests"**. The skill loads and follows the workflow.

## Manual edition vs paid edition

This is the workflow, the hard rules and the self-score checklist: it stays free, MIT-0,
and nothing in it is crippled.

The paid **Test Fix** edition by the same creator, WinSoftLabs, is the same method plus two
zero-dependency helper scripts that do the mechanical part — detect the runner, run once,
print failures as JSON, rerun only the failing files and classify each as flaky or
consistent. Paid edition on Agensi: https://www.agensi.io/r/WINSOFTLABS30?to=/skills/flaky-test-fixer-vitest-jest-playwright ($9, one-time).

## License

MIT-0 — see `LICENSE`. Use it, modify it, redistribute it, no attribution needed.
