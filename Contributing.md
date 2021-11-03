# Contributing

## I want to contribute to the project. What should I do?

1. Follow the [[Development]] guide to set up the project. Consider you will have to fork the project you want to contribute to.
2. Create a new branch from develop in your forked project.
```
git branch new-branch develop
```
3. Make an empty commit on this branch and push.
```
git commit -m 'message' --allow-empty
git push -u origin new-branch
```
4. Create a PR with this empty commit, from your new branch, to base repository's develop branch.
5. From this, any change you commit and push to your branch will be compared to base develop. Keep commiting until you finish developing your contribution and close your pull request so maintainers can revise it.
