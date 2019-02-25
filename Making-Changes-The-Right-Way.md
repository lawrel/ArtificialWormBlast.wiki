# So You Want to Make a Change?
__Hold up!__ Make sure you follow the procedure before committing or pushing to the remote repo.

1. Make sure you're on a feature branch. You can use `git checkout branch` to move into a branch. If you made changes to another branch, try:
```
git stash
git checkout <branch>
git stash pop
```
2. Make your changes!
3. Commit the changes to your branch: `git commit -m "I'm a commit message"`

# Keeping Feature Branches Up to Date:
We want to make sure that feature branches are up to date with `master`. To do this we merge master into the feature branch periodically, however this usually creates superfluous merge commits. We've all seen the `merged master into 'feature'` commits in the repository. Rebase solves this issue.

## Rebase
To properly update a feature branch:
1. Go to a feature branch: `git checkout <branch>`
2. Rebase master into the feature branch: `git rebase master`

## When to Rebase
__Only rebase on local commits__. That means don't rebase anything on the remote branch, and don't rebase other people's commits. If you want to do that, we still have `git merge`