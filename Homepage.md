# Github workflow
**Normal commits**

* Use `git add`, `git commit -m "INSERT COMMIT MESSAGE` and `git push` to save your local changes

**When changing to a new branch**

* `git stash` your local changes
* `git fetch && git checkout NEW_BRANCH_NAME` to switch to another branch
* `git stash pop` if you want to reapply your local changes

**Before making a pull request**

* `git fetch` to fetch the latest changes
* `git rebase origin/master` to put your changes on top of what's currently on master branch
* Fix merge conflicts if there are any
* `git log` to check that your latest commits are on top of everyone else's commits on master branch
* Test the app! Fix any problems, commit the changes
* If everything works fine, use `git push -f` to force push your changes to your remote branch