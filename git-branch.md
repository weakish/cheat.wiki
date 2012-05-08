Git branch
==========

Create and switch to a new branch:

    hg bookmark new

Switch back to `master`:

    git checkout master
    # do some commits

Show branches:

    git branch

Rebase new to master:

    git rebase master new

For multiple branches, check `git help rebase` for `--onto` option.

`git rebase` will abort on conflicts and leave conflict markers in files.
After manually resolve the conflict, tell git via `git add filename`, and 

    git rebase --continul
