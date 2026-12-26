# Issues and projects

Contents: Write an issue · Split large work · Labels, types, milestones · Triage and close · Projects board · Commands

## Write an issue
Search first, closed issues included: `gh issue list --state all --search "<words>"`. Add to an existing issue rather than open a second one.

One issue is one problem or one result. The title says what is wrong or wanted, so it makes sense in a list: "Checkout fails when the cart has a discount code", not "Checkout bug". Use the repository's issue template if it has one. Otherwise:

```
## Problem
Who is affected, what happens now. For a bug: steps, expected, actual, version, error text.

## Result wanted
What is true when this is done.

## Done when
- [ ] a check anyone can perform
- [ ] another one

## Not included
What this issue leaves out.
```

- Do not invent a cause, a number or a deadline. Write "Unknown" where it is unknown.
- Leave out secrets, customer data and unfixed security holes. In a public repository everybody reads the issue; see security.md.

## Split large work
Split when the work needs more than one pull request. Aim for one sub-issue to one branch to one pull request.

- **Parent issue:** the goal and the order. **Sub-issues:** the steps. Up to 100 for each parent, 8 levels deep; two levels are usually enough.
- **Blocked by / blocking:** use this when one issue cannot start before another. A sentence in the text does not show on the board.
- Show the owner the proposed list (title, size, what blocks what) before you create more than a few issues.

## Labels, types, milestones
- **Labels:** say what an issue is about. Reuse the ones there (`gh label list`); a few that everyone uses beat many. The default set (`bug`, `enhancement`, `documentation`...) is enough to start.
- **Issue types** (Bug, Feature, Task) are set up by an organization. In a personal account, use labels.
- **Milestone:** a release or a date that a group of issues must meet. Give it a due date only if the owner set one.
- **Assignee:** the person who does it now. No assignee means nobody has started.

## Triage and close
For each new issue: is it clear, is it a duplicate, how urgent is it, what is the next step? If a fact is missing, draft one question that asks for it.

Close with a reason and one sentence:
- `completed`: normally the merge does it through `Closes #n`. Close by hand only after you see the change in `main`.
- `not planned`: the owner decided against it.
- `duplicate`: point at the issue that stays open.

## Projects board
A project is a board over issues and pull requests, possibly from several repositories. For one small repository, issues and a milestone may be enough; say so rather than build a board nobody updates.

Set up a new one in this order:
1. **README and description** of the project: goal, what each view is for, who decides.
2. **Fields:** Status (Todo, In progress, In review, Done), Priority (High, Medium, Low). Add Size, Target date or Iteration only if someone will use them. A project holds up to 50 fields.
3. **Views:** a board by Status for daily work, a table by Priority for planning, a roadmap by date if there are dates.
4. **Automation** under the project's Workflows: setting closed issues and merged pull requests to Done is on from the start. Turn on "auto-add" for the repository's issues and "auto-archive" for old finished ones.
5. **Link** the project to its repository.

Keep it true:
- **One place for each fact.** The issue holds the task and its state, the pull request holds the change, `BUILD_LOG.md` holds what was done and why. In `BUILD_LOG.md`, name issues by number; do not copy their status.
- Move an item to In progress when a branch exists, to In review when the pull request is open. Let the merge move it to Done.
- Limit In progress. Finish or hand back an item before you start another.
- When the owner asks how the project stands, read the board and the repository now, not your memory. Report: done, in progress, blocked and by what, next, what needs the owner. A project status update ("On track", "At risk") carries the same for others to read; post one only when asked.

## Commands
Newer `gh` versions take relationships directly:
```bash
gh issue create --title "..." --body-file issue.md --label bug --milestone "v1.2" --parent 10 --blocked-by 11
gh issue edit 10 --add-sub-issue 12,13
gh issue close 14 --duplicate-of 9
gh issue close 15 --reason "not planned" --comment "..."
```
If `gh issue create --help` does not show `--parent`, use the REST API. It wants the issue's `id`, not its number:
```bash
id=$(gh api repos/OWNER/REPO/issues/12 --jq .id)
gh api repos/OWNER/REPO/issues/10/sub_issues -F sub_issue_id="$id"
gh api repos/OWNER/REPO/issues/13/dependencies/blocked_by -F issue_id="$id"   # 13 waits for 12
```

Projects take two steps, add then set, and work with ids:
```bash
gh project list --owner OWNER
gh project view 1 --owner OWNER --format json --jq .id                 # project id
gh project field-list 1 --owner OWNER --limit 50 --format json         # field and option ids
gh project item-add 1 --owner OWNER --url ISSUE_URL --format json --jq .id
gh project item-edit --project-id P --id ITEM --field-id F --single-select-option-id O
gh project item-list 1 --owner OWNER --limit 200 --format json
```
- The token needs the `project` scope, or `read:project` to read. Fine-grained tokens cannot reach projects that belong to a personal account. If access is missing, ask the owner; do not widen it yourself.
- `gh` cannot create views, workflows or iteration fields. Give the owner the clicks for those.

Official docs: docs.github.com/en/issues
