# Git in Practice

A hands-on Git field guide with animated browser lessons and a real commit history to explore. Start with the rollback exercise below to see how a one-line change moves through a team’s history.

## Try a selective rollback

A teammate added a server port to the Order Service configuration. Suppose that change has already been shared and needs to be undone. The application name and version must stay intact. [Inspect the original commit on GitHub](https://github.com/devendraghag/git-in-practice/commit/dc6446773e9033eac39aeed1013e07c25a1be498).

**1. Inspect the patch.** Clone the repository and ask Git exactly what changed in the configuration file.

```sh
git clone https://github.com/devendraghag/git-in-practice.git
cd git-in-practice
git show dc644677 -- application.txt
```

Look for the added line `+Server Port: 8080`. The version was already present when this commit was made.

**2. Revert on a local practice branch.** Start at the original commit so the exercise stays reproducible as the guide evolves. Committing requires a configured Git name and email.

```sh
git switch -c practice/rollback dc644677
git revert --no-edit dc644677
```

**3. Check both the file and the history.**

```sh
git diff 68e50c53 HEAD -- application.txt
git log -2 --oneline
```

The diff should be empty. The file matches the earlier version with the application name and version intact. The log should show two commits at the top: the revert and the original port change. This is why a revert works on a shared branch. Teammates can pull the correction, and a reviewer can still trace the original decision. Use `git switch main` to return to the guide.

## Browse the lessons

After cloning, open `index.html` in a browser for the animated walkthrough. The guide runs locally with no build step.

| Question | Lesson source |
| --- | --- |
| What will my next commit contain? | [Everyday commands](everyday.html) |
| How do I undo a staged edit or recover from a mistake? | [Undo and recover](recovery.html) |
| How can I inspect incoming changes before integrating them? | [Branches and remotes](remotes.html) |
| How do I take one feature from branch to merge? | [Branch workflow](branch-workflow.html) |
| How do I fix the message on my latest local commit? | [Amend a commit](amend-example.html) |
| How do I bring one fix onto a release branch? | [Cherry-pick a change](cherry-pick-example.html) |
| What happens to my local commits when the base branch advances? | [Rebase a branch](rebase-example.html) |

## Interview follow-ups

- **A fix is mixed in with unfinished feature work. How would you release it?** If the fix is isolated in one commit, cherry-pick it onto the release branch, inspect the patch, and test for dependencies on the feature work.
- **You staged a file and then edited it again. Which version will be committed?** Run `git diff --staged` to review the staged patch and `git diff` to see the later edits. A plain `git commit` records the staged snapshot.
- **Someone else has based work on your branch. Would you rebase it?** Rebasing can give replayed commits new IDs. Merging the updated base into the shared branch preserves the commits teammates already reference.

Use a disposable clone for exercises involving `git reset --hard` or `git clean`. A branch alone cannot restore discarded uncommitted edits or deleted untracked files.
