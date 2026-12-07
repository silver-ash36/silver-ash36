# Git Branching and Merging

## Branch
A branch is a movable pointer to a commit.
It allows developers to work on separate lines of development.

## HEAD
HEAD points to the currently checked-out branch or commit.

## Fast-Forward Merge
Fast-forward happens when the target branch has no independent commits.
Git moves the target branch pointer forward.

## Three-Way Merge
Three-way merge combines changes from two branches that have diverged.
Git uses their common ancestor and both branch tips.

## Merge Conflict
A merge conflict happens when Git cannot automatically combine changes.
The developer must resolve the conflicting content manually.

## Merge Commands
- git branch
- git switch
- git merge
- git log --oneline --graph --all
