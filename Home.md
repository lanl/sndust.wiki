Welcome to the sndust wiki!

# Info for developers

## Workflow

Git is a powerful tool for collaborative development. Every project has it's own approach and guildlines for developers and contributors, but all follow a similar procedure.

### Some nomenclature:

* `branch` indicates that the code history is being split. A `branch` allows developers to work on different parts of the code without needing to continually sync changes that are unrelated.
* `master` is the root branch of a repository. It will generally be the most stable version of the code, and care should be taken not to make changes to `master` without thorough testing.
* `commits` are signposts indicating how development has progressed. Every `commit` for a repository is identified with a hash string (unique id) and includes a message about what has been done to the code since the last `commit`. `commits` also allow for rollbacks to previous `commits`, so that changes that have unanticipated effects can be debugged without interrupting other development.
* A `merge` will bring two `branches` into a consistent state. Any two branches can `merge`, but this is most useful for keeping your development `branch` up-to-date with `master`, and for incorporating your development `branch` into `master`.

### Simple outline

1. Create your branch; `git checkout master; git checkout -b fix/my-update-branch`. Usually you will branch from `master`. This is not required but it's usually easier, as branches must be able to merge the `master` branch before they can get pulled into `master`
2. Work on your update. If your changes take time to complete, you may start to diverge from `master` updates, so it's a good idea to keep your branch up-to-date; `git checkout master; git pull` to sync your local repository with the remote. `git checkout fix/my-update-branch; git merge master` to bring in changes from `master` to your new branch. If `git merge` fails because of conflicts, see below.
3. Stage/commit changes locally; `git add . ; git commit -m "fixed foo the use the correct bar"`. This will store your changes to your local repository. You are free to continue working on it, but further changes will also have to be committed.
4. Push changes to remote; `git push origin fix/my-update-branch`. This sends your changes to the remote repository.
5. Open a [pull request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request). You may be asked to make changes to your branch before it is `merged` into the `master` branch.

### Managing `merge` conflicts

`git` will, to a great degree, `merge` changes to the code from many different branches without needing any developer input. However, there are times where `git` is unable to reconcile your `branch` with another, and you will have to decide which is correct before the `merge` can complete.

...
