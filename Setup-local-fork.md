1. Fork the repo on github to your local repository
2. Clone your forked version of the repo 
    - should look like: `$git clone git@github.com:<YOUR GITHUB NAME>/quiz-tracker-api.git`
3. in the current repo, change the remote URLs:
    1. set `origin` to the newly forked repo: `git remote set-url origin git@github.com:<github id>/<repo name>.git`
    2. set `upstream` to the original repo: `git remote add upstream git@github.com:<github id from where you forked>/<repo name>.git`
4. run: `git fetch upstream` to get all the branches on upstream repo
5. in your `master` branch, run: `git pull upstream master` to get changes
6. to push changes, run: `git push origin`
7. (bonus) to remove any branches on `origin` which are not on your local system, run: `git fetch --prune --all`
8. (bonus) to remove **all local** branches except `develop`, run: `git branch | grep -v “develop" | xargs git branch -D`