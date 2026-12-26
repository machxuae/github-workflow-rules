# Actions and releases

Contents: A safe workflow · Rules for workflows · Red checks · Required checks · Deploys · Releases

## A safe workflow
Start from this and add only what the project needs.
```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@<full commit SHA> # <version>
      - run: <the same test command you run locally>
```
Look the SHA up, never write one from memory:
```bash
gh api repos/actions/checkout/releases/latest --jq .tag_name
gh api repos/actions/checkout/commits/<tag> --jq .sha
```

## Rules for workflows
- **Least permission.** `contents: read` at the top; raise it in the one job that needs more.
- **Pin actions to a full commit SHA**, with the version in a comment. A tag can be moved to other code. Let Dependabot propose updates (security.md). A repository that uses GitHub's lockfile (`.github/workflows/actions.lock`) does not need this: regenerate that file with its tool, never by hand.
- **Fewer actions.** A short `run:` beats an unknown action. A new third-party action is a new dependency: name it in the pull request.
- **No untrusted text inside a script.** Titles, branch names and comments can carry commands. Pass them through `env:` and quote them:
  ```yaml
  env:
    TITLE: ${{ github.event.pull_request.title }}
  run: echo "$TITLE"
  ```
- **`pull_request`, not `pull_request_target`.** The second runs with the repository's secrets, and GitHub blocks it by default in public repositories. Never combine it with checking out or running the pull request's code. If something seems to need it, ask.
- **Secrets** live in Actions secrets, one value in each, never echoed. A secret that reached a log: delete the log and rotate it. For cloud accounts, prefer OIDC, which needs no stored key.
- **Keep publishing apart.** The job that publishes has its own token, does not restore caches that other workflows can write, and never runs an AI agent that reads issues or comments.
- **No self-hosted runner on a public repository:** anyone's pull request could run code on that machine.
- Check a workflow with `actionlint` if it is available. It has only been tested when it has run: read its result on the branch.

## Red checks
1. Read the failure itself: `gh pr checks <n>`, then `gh run view <run-id> --log-failed`. The first error matters, not the last line.
2. Run the same command locally.
3. Decide which it is:
   - **Your change:** fix it in the same branch.
   - **Already red on `main`,** or a service was down: show the evidence and ask the owner.
   - **Sometimes red:** re-run once (`gh run rerun <run-id> --failed`). If it then passes, report it as unreliable; do not call it fixed.
4. After three attempts at the same failure, stop and tell the owner what each one showed.
5. Never edit the test, the threshold or the workflow only to get green.

## Required checks
When a check is required before merging:
- It must report on the newest commit. A workflow skipped by a `paths:` or `branches:` filter stays "Pending" and blocks the merge forever. A job skipped by `if:` counts as passed. So let the workflow always start and put the condition on the job, only where a skip is truly fine.
- A job that `needs` a failed job is skipped, and may not block. Give a final summary job `if: always()` and make it fail unless every needed job succeeded.
- With a merge queue, the workflow also needs the `merge_group` event.

## Deploys
- Deploy from `main` only, with a job that names an `environment`, holds that environment's secrets, and never runs twice at once (`concurrency` without cancelling).
- Production waits for the owner. "Required reviewers" on an environment does this, but on Free, Pro and Team plans it exists only for public repositories. In a private one, use a manual `workflow_dispatch` that the owner starts.
- After a deploy, check the health endpoint and the changed behaviour, then report. Know the way back before you start.

## Releases
1. **Number** by semantic versioning, `vMAJOR.MINOR.PATCH`: breaking change, new feature, fix. Below 1.0.0 anything may break. Follow the repository's own scheme if it has one.
2. **Check:** the commit is in `main` and its checks are green. List what was merged since the last tag: `git log --oneline <last tag>..origin/main`.
3. **Draft:** `gh release create v1.2.0 --draft --generate-notes --target <commit SHA>`. Then rewrite the notes for the people who use it: what is new, what is fixed, **what breaks and what to do about it**.
4. Attach files while it is a draft. With immutable releases turned on, the tag and files are locked at publishing, and the tag name can never be used again.
5. **Publishing waits for the owner's yes** to this version and these notes. Then check that the tag points at the intended commit.

What people download must be built from the tagged commit, by the workflow, not on somebody's computer. A bad release gets a new patch version. Never move or reuse a published tag: people already have the old one.

Labels sort the generated notes, through `.github/release.yml`.

Official docs: docs.github.com/en/actions · docs.github.com/en/repositories/releasing-projects-on-github
