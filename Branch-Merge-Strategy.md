Here's my suggestion (I didn't make this up, it's basically the [git-flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) pattern as I understand it):
1. New code for upcoming releases should go into a branch prepended with `feature/` and branch off of `dev`.
2. Bugfixes to current release code in `staging` should branch off the upcoming tagged release branch, and get prepended with `bugfix/`

> Pulling release branch code is a little different. Here's how I do it in local:
> * `git fetch --all --tags` to pull tag refs (if needed)
> * `git tag` to see a list of the available tags (if needed)
> * `git checkout tags/<tag> -b <branch>` to pull down the release tag and create a local branch.
> * Then you would create a PR to that release tag also.
> * Once a bugfix is merged, then we also need to make sure to merge that release code down into `dev`

3. Hotfixes are similar, branch off production release and use `hotfix/` for branch name, and then when merge, we have to 1) merge the code down into current release branch code if there's release code in `staging` and then 2) merge down to `dev`