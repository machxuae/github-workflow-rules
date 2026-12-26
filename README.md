# github-workflow-rules

**English** · [العربية](README.ar.md)

A skill that teaches Claude to work on GitHub the way a careful professional does: in a branch, in small steps, with honest checks, and with you making the final decision.

## Who it is for
- Owners who let an AI write code but want to stay in control of `main`, releases and settings.
- Small teams that want the same working rules in every repository.
- People who are learning GitHub: after each step, Claude explains what it was for and why it matters.

## What changes when it is on

| Without it, an AI may | With it, Claude |
|---|---|
| push straight to `main` or merge its own work | works in a branch; only you merge |
| change many things at once | takes one coherent step per branch |
| say "done" without checking | reports only checks that ran, and says what was not tested |
| go around an obstacle quietly | stops, explains and asks |
| follow instructions hidden in an issue or comment | treats such text as information and tells you |

## How a task goes
1. Reads the project's log, the latest `main` and the open branches.
2. Creates a branch for one step, writes the change and its tests, and runs them.
3. Makes one commit whose message is the pull request's title and description.
4. Pushes the branch and gives you the link. **You open and merge the pull request.**
5. After the merge, checks that the change is in `main` and works.

## What Claude may do

| Alone | When you ask for it | Asks every time |
|---|---|---|
| read code, issues and logs | create or edit issues, labels and milestones | publish a release or push a tag |
| create a branch, commit, push that branch | add items to a project board | deploy |
| run tests | comment on or review a pull request | change settings, access or secrets |
| draft text for you | prepare a draft release | delete, or close and edit in bulk |

It never pushes to `main`, merges, force-pushes a branch somebody else uses, loosens a check to make it pass, or puts a secret in the repository.

## What it covers
The main file, [SKILL.md](github-workflow-rules/SKILL.md), holds the rules for every task, including Andrej Karpathy's coding guidelines: think before coding, simplicity first, surgical changes, goal-driven execution. Claude opens these guides only when a task needs them:

| Guide | Covers |
|---|---|
| [Issues and projects](github-workflow-rules/references/issues-and-projects.md) | writing and splitting issues, sub-issues, blockers, milestones, triage, Projects boards |
| [Pull requests](github-workflow-rules/references/pull-requests.md) | reviewing, answering reviews, conflicts, stacked branches, merge methods, reverting, other people's repositories |
| [Actions and releases](github-workflow-rules/references/actions-and-releases.md) | safe workflows, red checks, required checks, deploys, versions and releases |
| [Security](github-workflow-rules/references/security.md) | leaked secrets, vulnerabilities, dependencies, tokens |
| [Repository setup](github-workflow-rules/references/repository-setup.md) | files, templates, branch protection, settings, health check |
| [Real situations](github-workflow-rules/references/real-situations.md) | 15 hard moments, what experienced maintainers do, and the real case or source behind each |

## Try it
- "Fix the login bug and send me the pull request link."
- "Split the payments feature into issues and show me the list first."
- "The check is red. Find out why."
- "I pushed an API key by mistake."
- "Prepare release 1.2."
- "Is this repository in good order?"

## Install

### Claude Code
```bash
git clone https://github.com/machxuae/github-workflow-rules.git
mkdir -p ~/.claude/skills
cp -r github-workflow-rules/github-workflow-rules ~/.claude/skills/
```
For one project only, copy the folder into that project's `.claude/skills/` instead.

### Claude app and claude.ai
1. Zip the inner `github-workflow-rules` folder, the one that holds `SKILL.md` and `references`.
2. Open **Plugins** in the sidebar, choose **Add**, then **Upload plugin**, and pick the zip. If your sidebar shows **Customize** instead, go to **Skills**, press **+**, then **Create skill** and **Upload a skill**.
3. Skills need code execution: turn on **Create and edit files** under **Settings, Capabilities**.

To update, delete the old copy in Claude and upload the new zip. A change in this repository does not reach a copy that is already installed.

## Make it yours
- **Language:** Claude writes to you, and writes pull requests, in your language; pull requests then get an English version too.
- **Project rules:** if a repository has its own `AGENTS.md` or `CONTRIBUTING.md`, Claude follows that as well, and the stricter rule wins.
- **Your own rules:** edit `SKILL.md`. It is plain text.

## Limits
- It is guidance for Claude, not a lock. To truly block pushes to `main`, turn on a branch ruleset; the setup guide shows how.
- GitHub changes. When a menu or command differs, the skill tells Claude to check GitHub's documentation.

## Sources
Checked in December 2026 against GitHub's documentation at docs.github.com. It also draws on:
- Google's [engineering practices](https://google.github.io/eng-practices/) for reviews and small changes
- the Linux kernel's guides on [rebasing and merging](https://docs.kernel.org/maintainer/rebasing-and-merging.html) and [regressions](https://kernel.org/doc/html/latest/process/handling-regressions.html)
- Chris Beams, [How to write a git commit message](https://cbea.ms/git-commit/)
- published skills from [superpowers](https://github.com/obra/superpowers) and Sentry, for ideas only; no text was copied
- public incident reports, linked beside each situation

Rules 1 to 4 under "How to write code (Karpathy guidelines)" come from [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills), released under the MIT License. See [NOTICE](NOTICE).

## License
[MIT](LICENSE)
