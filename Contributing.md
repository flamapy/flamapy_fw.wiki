# Contributing

## I want to contribute to the project. What should I do?

1. Find one or more issues you want to resolve.
2. Follow the [[Development]] guide to set up the project. Consider you will have to fork the project you want to contribute to.
3. Create a new branch from develop in your forked project.
```
git branch new-branch develop
```
4. Make an empty [commit](#how-should-i-commit-?) on this branch and push.
```
git commit -m 'message' --allow-empty
git push -u origin new-branch
```

5. Create a PR with this empty commit, from your new branch, to base repository's develop branch.
6. From this, any change you commit and push to your branch will be added to the PR. Keep committing until you finish developing your contribution and close your pull request so maintainers can revise it.

## What can I contribute to?

You can contribute to any of the issues in any project.

## How should I name my branches?

As branches will be just locally created by collaborators, there is no need to follow a strict branch naming policy. However, try making them as descriptive as possible with a format such as **(feature/bug/hotfix)**-**short-description**.

## How should I commit?

Commits should be as **descriptive** and **atomic** as possible.

A first and mandatory commit has to be done, as mentioned before, to create the PR. This commit must contain a brief description and 