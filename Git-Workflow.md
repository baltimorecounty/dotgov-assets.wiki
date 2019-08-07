## Overview

Follow the standard [Github flow](https://guides.github.com/introduction/flow/) when working on features, bugs and hot-fixes.

## Protected Branches

- **integration** - the latest, greatest development code. Feature branches are merged into this branch.
- **master** - the latest, greatest production code. Hot-fixes are merged into this branch.
- gh-pages - this branch is not protected, but should not be committed to manually. Our build process will managed this branch.

## Hotfixes

This is the nonstandard process for the release of web features, once the [[definition of done]] has been satisfied. This situation arises when an issue needs to be resolved in production ASAP.

_**All releases must be authorized by the Web Services Manager (Heather List) or Team Lead (Dan Fox).**_

1. Make sure your issues are added to the issue list. Make sure you're documenting as if someone else will be following the directions.
1. Confirm the release timing with the team. 
1. Bring your development branch up to date with master.
    1. UPDATE YOUR LOCAL MASTER AND INTEGRATION!!!
    1. `git checkout -b <dev branch name>`
    1. Make your fixes.
    1. Commit.
    1. Push your changes to github.
    1. Verify on the branches page that your branch is 0 commits behind master.
1. Perform a final test of your feature in dev.
1. [Create a release](https://help.github.com/articles/creating-releases/) for your Hotfix, documenting what's being released or fixed. Tip: Copy an existing hotfix and update accordingly.
1. Submit a Pull Request for your hot-fix branch to master.
1. Once the previous pull request is performed, integrate master down to integration.
1. Coordinate the release materials with the team, and determine who will do the installation. (In most cases it will probably be you.) 
1. After the release, send out the release note to the team.