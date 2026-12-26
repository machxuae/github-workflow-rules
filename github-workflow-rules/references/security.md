# Security

Contents: A secret leaked · Keep secrets out · Vulnerabilities · Dependencies · Tokens and access · Settings to turn on

## A secret leaked
Order matters: the key is dangerous until it is revoked, wherever the text went.
1. **Stop and tell the owner now:** which kind of key, which file and commit, public or private repository. Never repeat the value.
2. **The owner revokes it at the provider** and creates a new one. If something live uses it: create the new key, switch, then revoke the old one. For an active key in a public repository, revoke first. Then test that the old key is refused.
3. **Replace it** where it is used, through secrets or environment variables, and test each service.
4. **Look for misuse** in the provider's log and GitHub's security log.
5. **Clean the code** in a normal branch: remove the value, add the file to `.gitignore`.
6. **History:** a revoked key usually needs no rewrite. Rewriting changes every later commit, breaks open pull requests and clones, and still leaves copies in forks. Only for data that cannot be revoked, such as customer data, and only as the owner's decision.
7. Close the alert as revoked. Write down what happened and what prevents it next time.

If it was committed but **not pushed**, take it out of the local commit before pushing, and tell the owner. Rotation is then their choice.

## Keep secrets out
- `.env` in `.gitignore`; an `.env.example` with names and no values.
- Before each commit, read `git diff --cached`. If `gitleaks` is available, run it.
- If push protection blocks a push, it found a secret: remove it from the commit. Never choose the bypass; that is the owner's call.
- Test data is invented, never copied from customers. The same goes for screenshots and logs.

## Vulnerabilities
Do not describe an unfixed hole in a public issue, pull request, branch name or commit message. Tell the owner privately. In a public repository, use a private security advisory, and publish after the fix. In somebody else's project, follow its `SECURITY.md`; the owner sends the report.

For a scanner's alert: check that the vulnerable code is really reached, then fix, or give the owner the reason to dismiss it. Do not dismiss alerts yourself.

## Dependencies
- Before you add one, check that it is needed, maintained, compatibly licensed, and spelled exactly right: look-alike names are a known attack. Name it in the pull request.
- Commit the lockfile, and install from it in CI.
- Dependabot in `.github/dependabot.yml`; add one entry for each package system in the repository:
  ```yaml
  version: 2
  updates:
    - package-ecosystem: github-actions
      directory: /
      schedule:
        interval: weekly
      groups:
        actions:
          patterns: ["*"]
  ```
- Treat its pull requests like any other: read the release notes, run the tests, the owner merges. Security updates first, major versions one by one.
- Dependabot **alerts** do not cover actions pinned to a SHA; its version updates do.

## Tokens and access
- Fine-grained token, only the needed repositories, only the needed permissions, with an expiry date. In a workflow, the built-in `GITHUB_TOKEN` is usually enough.
- Creating a token, adding a person or an app, and any change of permission belong to the owner. Tell them the smallest access that does the job.
- Never print a token, put it in a remote URL or commit it.

## Settings to turn on
Suggest these; the owner turns them on under Settings.
- **Every repository:** two-factor sign-in on the account, Dependabot alerts and security updates.
- **Public repository, free:** secret scanning, push protection, code scanning, private vulnerability reporting, a `SECURITY.md`.
- **Private repository:** secret scanning and code scanning need an organization on a paid plan. Without them, rely on `gitleaks` and on reading the diff, and say that this is weaker.

Official docs: docs.github.com/en/code-security
