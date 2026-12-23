# github-workflow-rules

A skill for Claude that sets safe, clear rules for any code or GitHub work:

- Work only in a branch. Never write to `main`, never merge, never force-push a shared branch. The owner merges.
- One coherent step per branch, with tests, a `BUILD_LOG.md` update and one commit whose message becomes the pull request title and description.
- Pull request descriptions in the owner's language, covering phase, step, status, what changed and the checks that really ran.
- Andrej Karpathy's coding guidelines: think before coding, simplicity first, surgical changes, goal-driven execution.
- Stop and ask the owner at any problem instead of working around it.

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

1. Zip the `github-workflow-rules` folder, so the zip holds the folder with `SKILL.md` inside it.
2. In claude.ai, open Settings, then Capabilities (or Skills), and upload the zip as a skill.
3. Turn the skill on.

## Credits

Rules 1 to 4 under "How to write code (Karpathy guidelines)" come from
[andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills), released under the MIT License.
See [NOTICE](NOTICE).

## License

[MIT](LICENSE)
