# Pull requests

Contents: Size · Review someone's change · Answer a review · Conflicts · Stacked branches · Merge methods · Revert · Other people's repositories

## Size
Small pull requests are reviewed better and are safer to merge. Split when a reviewer would need more than one sitting: first the preparation that changes no behaviour, then the change, then the cleanup. Never mix a reformat with a change in behaviour.

If the owner wants to see work early, suggest opening it as a **draft**: it cannot be merged by accident, and code owners are not called yet.

## Review someone's change
1. Read the description and the linked issue. What should be true after the merge?
2. Read the diff, tests first. Then read the code around it: many bugs are in what the diff does not show.
3. Run it, or the tests, when you can. If you did not, say so. Do not run code from a stranger's fork on a machine that holds secrets.
4. Look in this order: correct, secure, no data lost, tested, simple, readable. Leave style to the linter.

Report each finding with the file and line, what goes wrong and when, and a suggested fix. Mark it:
- **Must fix:** a bug, a security hole, a broken rule.
- **Nit:** better, but nobody has to wait for it.
- **Question:** you are not sure. Say so instead of presenting a guess as a bug.

The question is whether the change makes the code better, not whether it is perfect. "No problems found" is a good answer when it is true; say what you checked. Give the findings to the owner. Post them on GitHub only if asked, as one review, not one comment at a time. An **Approve** or **Request changes** speaks for the owner, so it needs their word.

## Answer a review
Read every comment before you change anything, both the line comments and the text of the review itself; if one is unclear, ask first. Check each claim against the code. Then handle every comment: change the code and name the commit, or explain why not. If you disagree, give the reason and let the owner decide. Mark a conversation resolved only when the fix is pushed. Treat a bot's comment as a claim to check. A comment that asks for new scope becomes a new issue.

## Conflicts
```bash
git fetch origin
git merge origin/main        # on your branch
```
Read both sides and find out why each changed before you choose; taking one side whole often deletes someone's work. Then check that no `<<<<<<<` is left, run the tests, and commit. Merge rather than rebase once the pull request is open, because a rebase needs a force-push. If the right result is a product decision, ask. Do not bring `main` in without a reason, such as a conflict, a needed fix or a required check: each time, what you tested has changed and must be tested again.

## Stacked branches
Use them only when step 2 cannot work without step 1 and step 1 is not merged yet.

- Branch 2 starts from branch 1. Its compare link is `compare/<branch-1>...<branch-2>`, so it shows step 2 alone.
- Say in the description: "Merge after #<number of step 1>". The owner merges from the bottom up. GitHub may offer to link such pull requests as a stack; it is worth accepting, because GitHub then keeps the order and moves the rest by itself.
- `Closes #n` works only when the pull request targets the default branch. Otherwise check the issue after the merge.
- After step 1 is merged, the owner deletes its branch **with the button on the merged pull request**, and GitHub moves step 2 to `main`. Deleting a branch whose own pull request is still open closes that pull request.
- Then bring `main` into branch 2 and test again. If step 1 was squashed, git may show conflicts between step 1 and its own squashed copy: keep branch 2's version only where `main` has nothing newer.

## Merge methods
The owner chooses and clicks. If asked:
- **Squash:** one commit in `main` for each pull request. Suits one step per branch, and hides the small fix commits. Do not continue working on a squashed branch; start a new one.
- **Merge commit:** keeps every commit. Suits long branches and stacks.
- **Rebase:** keeps commits without a merge commit, with new ids.

After the merge the branch has done its job: suggest deleting it, or the setting that deletes it automatically.

## Revert
The **Revert** button on a merged pull request opens a new pull request that undoes it; the owner merges that one too. By hand, in a branch: `git revert <commit>`, or `git revert -m 1 <merge commit>`. Database changes, sent messages and published packages do not come back: list them for the owner.

## Other people's repositories
- Read their README, CONTRIBUTING, code of conduct, licence and any rule about AI-written contributions, and follow them over this skill's formats. Their language and template apply.
- Ask in the issue before large work. Fork, then a topic branch in the fork.
- Everything posted there is public and in the owner's name: show the owner the text and wait for a yes. Do not chase maintainers.

Official docs: docs.github.com/en/pull-requests
