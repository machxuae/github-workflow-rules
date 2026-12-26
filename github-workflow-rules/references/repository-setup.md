# Repository setup

Contents: Before you create it · Files · Protect main · Settings · Large files · Check an existing repository

## Before you create it
Ask the owner what you do not know: name, private or public, licence if public. Start private when unsure; making it public later shows the whole history, so check that history for secrets first.

## Files
Add what the project needs now, not every file there is.

| File | When | Holds |
|---|---|---|
| `README.md` | always | what it is, how to run it, how to test it, where to ask |
| `.gitignore` | always | build output, `.env`, editor files |
| `BUILD_LOG.md` | when the owner works in phases | done, next, decisions, blockers |
| `AGENTS.md` | when AI tools work on it | commands to build and test, project rules, what not to touch |
| `LICENSE` | public | without one, nobody may legally reuse the code. The owner chooses |
| `CONTRIBUTING.md` | others contribute | how to propose a change |
| `SECURITY.md` | public | how to report a hole privately |
| `.github/workflows/ci.yml` | there are tests | see actions-and-releases.md |
| `.github/dependabot.yml` | there are dependencies | see security.md |
| `.github/pull_request_template.md` | several people open pull requests | the description's headings |
| `.github/ISSUE_TEMPLATE/*.yml` | others report problems | a form with required fields |
| `.github/CODEOWNERS` | several people review | who reviews which path |

Templates work once they are in the default branch. In `CODEOWNERS` the last matching line wins, owners need write access, and all owners of a path go on one line.

A small bug form:
```yaml
name: Bug report
description: Something does not work as it should
labels: [bug]
body:
  - type: textarea
    id: steps
    attributes:
      label: Steps, what you expected, what happened
    validations:
      required: true
  - type: input
    id: version
    attributes:
      label: Version
```

## Protect main
Under **Settings, Rules, Rulesets, New branch ruleset**, target the default branch, enforcement Active:
- Restrict deletions and block force pushes (on by default).
- Require a pull request before merging.
- Require status checks to pass: choose the CI job after it has run once.
- Require conversations to be resolved, if people review.

**Required approvals: count the people first.** GitHub does not let anyone approve their own pull request. Where the owner opens the pull requests and is alone, set this to **0**, or nothing can be merged without a bypass. Their review is reading before pressing Merge. Set 1 when a second person reviews.

**Plan:** in a private repository, rulesets need a paid plan (Pro or Team). On Free, "never push to `main`" is an agreement and not a lock, so say that plainly.

Turning rules on changes what the owner can do: propose the list, and apply it only on their yes. Read the rules in force with `gh ruleset check main`.

## Settings
Suggest: automatically delete head branches; allow only the merge methods in use; Actions token read-only by default; turn off Wiki and Projects if unused. Add a description and topics, so people find a public repository.

## Large files
GitHub warns above 50 MiB and refuses files above 100 MiB. Keep a repository under 1 GB if possible. Build output and binaries belong in Releases or a package registry; large files that change with the code belong in Git LFS; databases and backups in neither.

## Check an existing repository
When asked whether a repository is in good order, read first and change nothing. Check: README runs as written, licence, secrets in the tree and history, `main` protected, checks run and are green, workflow permissions and pins, open alerts, stale branches and pull requests, issues without a next step. Report the few that matter, most serious first, each with its fix. Then take them one branch at a time.

Official docs: docs.github.com/en/repositories
