# github-workflow-rules

A skill for Claude that sets safe, clear rules for any code or GitHub work:

- Work only in a branch. Never write to `main`, never merge, never force-push a shared branch. The owner merges.
- One coherent step per branch, with tests, a `BUILD_LOG.md` update and one commit whose message becomes the pull request title and description.
- Pull request descriptions in the owner's language, followed by English if that is another language, covering phase, step, status, what changed and the checks that really ran.
- Andrej Karpathy's coding guidelines: think before coding, simplicity first, surgical changes, goal-driven execution.
- Stop and ask the owner at any problem instead of working around it.
- A clear list of what the AI may do alone, what needs the owner's request, and what it must ask about every time.

It also has short guides that Claude opens only when the task needs them:

| Guide | Covers |
|---|---|
| [Issues and projects](github-workflow-rules/references/issues-and-projects.md) | writing and splitting issues, sub-issues, blockers, milestones, triage, Projects boards |
| [Pull requests](github-workflow-rules/references/pull-requests.md) | reviewing, answering reviews, conflicts, stacked branches, merge methods, reverting, other people's repositories |
| [Actions and releases](github-workflow-rules/references/actions-and-releases.md) | safe workflows, red checks, required checks, deploys, versions and releases |
| [Security](github-workflow-rules/references/security.md) | leaked secrets, vulnerabilities, dependencies, tokens |
| [Repository setup](github-workflow-rules/references/repository-setup.md) | files, templates, branch protection, settings, health check |
| [Real situations](github-workflow-rules/references/real-situations.md) | 15 hard moments, what experienced maintainers do, and the real case or source behind each |

The guides follow GitHub's own documentation at docs.github.com, checked in December 2026, and draw on:

- Google's [engineering practices](https://google.github.io/eng-practices/) for reviews and small changes
- the Linux kernel's guides on [rebasing and merging](https://docs.kernel.org/maintainer/rebasing-and-merging.html) and [regressions](https://kernel.org/doc/html/latest/process/handling-regressions.html)
- Chris Beams, [How to write a git commit message](https://cbea.ms/git-commit/)
- published skills from [superpowers](https://github.com/obra/superpowers) and Sentry, for ideas only; no text was copied
- public incident reports, linked beside each situation

If a repository has its own `AGENTS.md` or `CONTRIBUTING.md`, the skill follows it too, and the stricter rule wins.

## Install

### Claude Code

Copy the `github-workflow-rules` folder into your skills folder:

```bash
git clone https://github.com/machxuae/github-workflow-rules.git
mkdir -p ~/.claude/skills
cp -r github-workflow-rules/github-workflow-rules ~/.claude/skills/
```

To use it in one project only, copy it into that project's `.claude/skills/` folder instead.

### claude.ai

1. Zip the `github-workflow-rules` folder, so the zip holds the folder with `SKILL.md` and `references` inside it.
2. In claude.ai, open Settings, then Capabilities (or Skills), and upload the zip as a skill.
3. Turn the skill on.

## Credits

Rules 1 to 4 under "How to write code (Karpathy guidelines)" come from
[andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills), released under the MIT License.
See [NOTICE](NOTICE).

## License

[MIT](LICENSE)
