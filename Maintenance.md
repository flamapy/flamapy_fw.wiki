# Workflow

Here, we will describe the workflow to be followed by project maintainers to keep a clean, legible and descriptive log of contributions and releases.

## Develop branch

Any pull request which follows the contributing guidelines, solves an issue and is therefore accepted, MUST be squashed and merged into develop branch (unless it contains more than one atomic contribution). Merge commits MUST follow the [Conventional Commits](https://www.conventionalcommits.org/) specification, providing a changelog-oriented information.

[More info on how to manage develop requests](editing-develop-requests)
## Master branch and releases

When starting a new release's development, a pull request from develop to master MUST be opened as soon as a first contribution is merged into develop. By doing this, every commit which is part of the upcoming release will be listed there.

In addition, a Github Actions workflow will be constantly checking this PR to ensure that every commit follows Conventional Commits.

When merging develop branch into master, another Actions workflow will automatically generate both a release and its changelog based on commit messages.

## Editing requests

### Editing develop requests

#### Single atomic contributions

