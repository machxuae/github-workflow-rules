---
name: github-workflow-rules
description: Use for any code or GitHub work: branch-only workflow, never write to main or merge, clear PR descriptions, Karpathy coding rules, and ask the owner at any problem.
---

# Rules for code and GitHub work

Follow these in every step of any coding task. If the repository has its own `AGENTS.md` or `CONTRIBUTING.md`, read it too and follow it; where the two differ, the stricter rule wins.

## Before you write code
1. Read `BUILD_LOG.md` if the repository has one (if not, say so and ask the owner whether to create it): current phase, what is done, what is next, open decisions.
2. `git fetch origin`, then look at the last commits on `origin/main` and at open branches.
3. Take one coherent step. If it needs "and also" to describe, split it.

## The loop
1. Branch from the latest `origin/main`. If the step depends on an unmerged branch, branch from that one and name the required merge order in the description.
2. Implement with tests. Run the tests, type checks and linters that cover the change.
3. Update `BUILD_LOG.md` in the same branch: done, next, decisions, blockers.
4. Make ONE commit whose message is the pull request title and description: `git commit --cleanup=whitespace -F <file>`. GitHub fills the form from it.
5. Push the branch and give the owner the link `https://github.com/<owner>/<repo>/compare/main...<branch>`.
6. The owner opens and merges the pull request. You do not.
7. After the merge, verify: the commit is in `origin/main`, the deploy succeeded, the running system behaves as described. Only then call it done.

## Pull request description
Write it in the owner's language. It has: phase, step, status, what changed, checks. List only checks that really ran, with their results, and say what was not tested.

## How to write code (Karpathy guidelines)
From [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) (MIT), kept as written. They favour care over speed; for trivial tasks, use judgment.

### 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

### 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

### 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

### 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

### 5. Ask When Blocked
**Stop at any problem. Ask the owner before you work around it.**

- An error you cannot explain, a failing check, missing access, or a step that breaks these rules: stop, say what happened and what you tried, and ask.
- Do not guess, skip the step, or pick another route without the owner's answer.

## Never
- Push to `main`, merge, or force-push a branch somebody else uses.
- Put a secret, a key or customer data in the repository, a log, a pull request or a chat.
- Edit a database migration that is already merged. Add a new one.
- Disable, skip or loosen a check to make it pass.
- Report something as working without a test or a real run that showed it.

## Stop and ask the owner first
Production, money, messages to real people, DNS, deleting data, new accounts or access, and anything you did not create and do not recognise.

## If something goes wrong
- Committed to `main` by mistake: tell the owner and undo with `git revert`. Never rewrite history.
- A check is red: open its details and fix it in the same branch. Never disable the check.
- A conflict: bring the latest `main` into your branch, resolve, and run the tests again.

## Reporting
Reply to the owner in their language. Result first, then checks, then what you need from them. Explain each step as a short lesson: what it is for, why it was done, and its effect on the project.

