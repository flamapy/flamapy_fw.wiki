# I want to contribute to the project. What should I do?

1. Find one or more issues you want to resolve. Make sure nobody else is working on such issues.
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

5. Create a PR with this empty commit, from your new branch, to base repository's develop branch. This PR's name must end with a keyword such as "solves" or "fixes" followed by the issues it solves (e.g., solves #115 #120)
6. From this, any change you commit and push to your branch will be added to the PR. Keep [committing](#how-should-i-commit) until you finish developing your contribution and mention a maintainer so they can revise it. Check [this](#what-do-i-have-to-do-to-get-my-request-accepted) to know the requisites to get you request accepted.

# What can I contribute to?

You can contribute to any of the issues in any project.

# How should I name my branches?

As branches will be just locally created by collaborators, there is no need to follow a strict branch naming policy. However, try making them as descriptive as possible with a format such as **(feature/bug/hotfix)**-**short-description**.

# How should I commit?

Commits should be as **descriptive** and **atomic** as possible.

## First commit

A first and mandatory commit has to be done, as mentioned before, to create the PR. This commit should contain a brief description of the remaining work.

This allows other collaborators to know you are already working on these issues.

## Descriptive commit messages

Commit messages should be as short and descriptive as possible, including less than 80 characters, and answering the questions **how**, **what** and/or **why** regarding the changes. Some good examples are:

* Fixed product count operation including products with non-existent features.
* Improved readability on Node methods.
* fm_metamodel Features now include Attributes for UVL parser.

## Atomic commits

* Your commits must be as small as possible.

* The biggest commit allowed would be a single commit that solves an entire issue. This is doable and recommended for small issues.

* If your PR resolves multiple issues, you can never solve multiple issues in a single commit.

* For bigger issues, it is better to split your work on multiple commits. These should be single-purpose commits with sections of code that are functional despite not solving the entire issue.


# I found an error while working in a project. What should I do?

## The error found is outside the scope of my work.

1. Make sure it is an actual error and not a bad interaction between your code and the rest of the project.
2. [Open an issue](#how-and-when-can-i-open-a-new-issue) to keep track of the error.
3. You can assign the issue yourself if you either want to fix the error or need to do so for your code to work. In any case, please comment your PR to tell you are working on that issue.

## The error found comes from my own code.

* Fix it as soon as possible to prevent it from scaling.
* If you have already committed the code, try rolling back or finding a solution that leaves your [PR as clean as possible](#clean-pull-requests).

# How and when can I open a new issue?

You can open an issue any time you find a bug or an idea to implement in a project. Whatever the reason is, issues will keep track of the remaining and finished tasks in projects. To keep the issues environment as efficient as possible, please consider the following practices:

* Provide a descriptive short title. Use description to give more in-depth details.
* Use labels to make your issues easier to filter.
* For bugs, try to find and mention the author of the code which is failing.
* For bugs, include as many details as possible to make them replicable and testable.
* Keep your notifications on so you know about mentions or comments on your issues.

# What do I have to do to get my request accepted?

## Mandatory conditions

* Your code must work and provide a solution to its correspondent issues.
* **pytest** command must return no errors.
* Code quality commands **prospector** and **mypy famapy** must return no messages.
* You must include functional testing to newly implemented features.

## Recommendations and good practices

These practices are not mandatory, but consider that highly messy contributions can be rejected. They also make it easier for maintainers to revise your requests, allowing them to give you feedback instead of just rejecting your contribution.

### Clean pull requests

* Keep your commits [atomic](#atomic-commits) and [descriptive](#descriptive-commit-messages).
* Avoid committing fixes for your own code. Rollback instead, for example, through *git rebase*.
* You PR should end up looking like a history of concurrent descriptive commits that add up functionality until the issue is resolved.

### Clean code

* Modularize your code with descriptive function names.
* Comment your code, but do not overdo it.
* Keep your lines short and readable.
* Use descriptive variable names.