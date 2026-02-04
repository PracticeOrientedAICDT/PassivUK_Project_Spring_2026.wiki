## Git Cheat Sheet
See [here](https://git-scm.com/cheat-sheet) for a git cheat sheet with most of the commands you could ever need!

## Code Flow ([source](https://dev.to/couchcamote/git-branching-name-convention-cch)):

There are various types of branches we will use. These are detailed in the following table:

| Branch | Description | Merges into |
| --- | --- | --- |
| temp | Temporary branches for experimentation or features (see below) | dev or master |
| dev | Development branch, this is our working branch | test |
| test | Code ready for testing | master |
| master | Main branch, this is our final solution and should only contain working and tested code! | N/A |

The dev, test and master branches are permanent and protected within our repository. The temporary (temp) branches will serve many purposes, and the conventions for these are detailed in the next section. To merge into the development or main branches will require a merge/pull request (TBC) and a review and approval from another member of the team.

The main flow of our code will be:

```mermaid
flowchart LR
    dev --> test --> master
```

## Temporary branches naming conventions ([source](https://dev.to/couchcamote/git-branching-name-convention-cch))

There are various types of temporary branches we may make, the naming follows this format:

`<branch-type>/<description-of-purpose>`.

The description should be reasonably short, using lower case letters and hyphens.

Type options:
* `feature` - new modules, functionality, etc.
* `bugfix` - fix bugs in existing functionality in dev
* `hotfix` - like bugfix but on master branch (only in time critical situations)
* `release` - branch for tagging a specific release version
* `experimental` - new features or ideas, playing around, not specifically to use but may be
* `merging` - optional branch for resolving merge conflicts

The overall flow for all our branches will follow:
```mermaid
flowchart LR
    dev --> id1([feature]) --> id6([merging]) --> dev --> id2([bugfix]) --> dev --> id3([experimental]) --> dev --> test --> master --> id4([hotfix]) --> id7([merging]) --> master --> id5([release]) --> master
```

## Commit messages
We follow the ["Conventional Commits 1.0.0"](https://www.conventionalcommits.org/en/v1.0.0/) specification.

Commits will follow the following structure:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

Type options:
* fix - patch bugs
* feat - introduces new features
* docs - related to documentation
* others (see [here](https://www.conventionalcommits.org/en/v1.0.0/) )

## Code Style
We will follow the code styles outlined in the [PEP8 Style Guide for Python Code](https://peps.python.org/pep-0008/).

In order to enforce this, we have a ruff pipeline which will help us with linting.