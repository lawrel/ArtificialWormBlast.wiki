# So You Want to Make a Change?
__Hold up!__ Make sure you follow the procedure before committing or pushing to the remote repo.
Do this every time you are starting a new feature.

## 1. Pull Changes From _origin/master_
Make sure to pull changes from the remote branch before anything else. Checkout your local master branch. `git checkout master` then use `git pull` to do this properly.

## 2. Move Into Feature Branch.
(Feature branch will be local and not remote)
Create a new branch for the feature. `git checkout -b "feature_name"`
This is possible but requires merging or rebase. Go back to your feature branch with: `git checkout branch`. Then rebase from master.

If you accidentally made changes on another branch, try:
```
git stash
git checkout <branch>
git stash pop
```
This will move your changes into the correct branch.

## 3. Commit the Changes
`git add -u`
`git commit -m "commit message (make this useful simple summary of what you changed)"`

## 4. Merging or Rebasing
Once you have completed your feature and it is working nice. Time to merge it. We will use the repo;s master to hold new development features. Pull the remotes master into your feature branch to make sure everything is up to date, and fix all merge conflicts. Push your feature branch into the remotes master.

##5. Production Branch
This branch will always be working and ready to go at anytime. I'm think at the Wednesday meetings when we all agree that we like what we have in master and it working bug free. Production will be updated to point to the head of master.

# Keeping Feature Branches Up to Date:
We want to make sure that feature branches are up to date with `master`. To do this we merge master into the feature branch periodically, however this usually creates superfluous merge commits. We've all seen the `merged master into 'feature'` commits in the repository. Rebase solves this issue.

## Rebase
To properly update a feature branch:
1. Go to a feature branch: `git checkout <branch>`
2. Rebase master into the feature branch: `git rebase master`

## When to Rebase
__Only rebase on local commits__. That means don't rebase anything on the remote branch, and don't rebase other people's commits. If you want to do that, we still have `git merge`