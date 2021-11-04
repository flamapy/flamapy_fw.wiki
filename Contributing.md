# Contributing

## I want to contribute to the project. What should I do?

1. Find one or more issues you want to resolve. Make sure there is nobody else working on such issues.
2. Follow the [[Development]] guide to set up the project. Consider you will have to fork the project you want to contribute to.
3. Create a new [branch](#how-should-i-name-my-branches) from develop in your forked project.
```
git branch new-branch develop
```
4. Make an [empty commit](#first-commit) on this branch and push.
```
git commit -m 'message' --allow-empty
git push -u origin new-branch
```

5. Create a PR with this empty commit, from your new branch, to base repository's develop branch.
6. From this, any change you commit and push to your branch will be added to the PR. Keep [committing](#how-should-i-commit) until you finish developing your contribution and close your pull request so maintainers can revise it.

## What can I contribute to?

You can contribute to any of the issues in any project.

## How should I name my branches?

As branches will be just locally created by collaborators, there is no need to follow a strict branch naming policy. However, try making them as descriptive as possible with a format such as **(feature/bug/hotfix)**-**short-description**.

## How should I commit?

Commits should be as **descriptive** and **atomic** as possible.

### First commit

A first and mandatory commit has to be done, as mentioned before, to create the PR. This commit must follow this format:

*Brief description*. Resolves #ISSUE1, resolves #ISSUE2...

This allows other collaborators to know you are already working on these issues.

### Descriptive commit messages

Commit messages should be as short and descriptive as possible, including less than 80 characters, and answering the questions **how**, **what** and/or **why** regarding the changes. Some good examples are:

* Fixed product count operation including products with non-existent features.
* Improved readability on Node methods.
* fm_metamodel Features now include Attributes for UVL parser.

### Atomic commits

* Your commits must be as small as possible.

* The biggest commit allowed would be a single commit that solves an entire issue. This is doable and recommended for small issues.

* If your PR resolves multiple issues, you can never solve multiple issues in a single commit.

* For bigger issues, it is better to split your work on multiple commits. These should be single-purpose commits with sections of code that are functional despite not solving the entire issue.


## I found an error while working in a project. What should I do?

TODO

## What do I have to do to get my request accepted?

TODO