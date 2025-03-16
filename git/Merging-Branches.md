## Merging branches

SOURCE_BRANCH - branch from where you want to get changes
TARGET_BRANCH - branch into which changes will be merged

First, get the name of all branches in the remote repository:
```
git branch -r
```
A list of branches in the form `origin/BRANCH_NAME` is displayed.
From this list you choose which is the SOURCE_BRANCH and which is the TARGET_BRANCH.
For every single case described below you must ALWAYS identify the SOURCE_BRANCH and the TARGET_BRANCH.

## Merging a single branch

When talking about merging a single branch, it means to merge a branch named BRANCH_NAME located in the remote repository and the local copy of that branch that you have on your computer when you did `git checkout BRANCH_NAME`.

### Merge remote branch into local branch

You do this when there are changes in the remote branch that are not present yet in your local branch.

#### There are no conflicts

This will be the case when two developers are working in the same branch, developer A did a `push` of his changes to the remote branch, but developer B has still not finished working on his changes. When developer B commit and push his changes, git will reject the push, even if there is no conflict. This is because developer B is pushing his changes to a remote branch that, from the point of view of his local copy, has not changed at all, but in reality the remote branch has changed, therefore the remote branch with no changes no longer exists.
To solve this you have to merge the remote branch (SOURCE_BRANCH) into the local branch (TARGET_BRANCH) (remember that in this specific case, SOURCE_BRANCH and TARGET_BRANCH are the same name):
```
git checkout TARGET_BRANCH
git pull
git merge origin/SOURCE_BRANCH
```

Now the TARGET_BRANCH have the same changes as SOURCE_BRANCH, and you can push your changes to SOURCE_BRANCH, which is the remote branch, with `git push`.

#### There are conflicts

Following the instructions in the section above, when you `git merge ...` you may get a message of 'Merge conflict...'. Do `git status` to see the conflicts, which you will see below a section 'Unmerged paths:'. Proceed to [solve the conflicts]().


### Merge local branch into remote branch

This is basically just pushing to the remote branch:
```
git push
```
If the push is rejected and the pull shows a 'divergent branches' message, follow the instructions above.


## Merging two branches

Here you will be **merging remote branches**, but it is done locally.
This may work merging between local branches, but have not tested yet.

### There is no conflict

As an example, in this case you have TEAM_A_BRANCH and DEVELOPER_C_BRANCH.
After identifying which is which, get into the target branch:
```
git fetch
git checkout TARGET_BRANCH
git pull origin TARGET_BRANCH
```

Then merge the source branch into the target branch:
```
git merge origin/SOURCE_BRANCH
```

When merging, you may be asked to modify commit message. Leave it as is.
Finally, just push the changes of the merge to the remote TARGET_BRANCH:
```
git push
```

The results: in the remote branches, TARGET_BRANCH have all of the changes of SOURCE_BRANCH, but SOURCE_BRANCH is still the same as before the merge since the objective was not to update SOURCE_BRANCH.

#### There are conflicts

Following the instructions in the section above, when you `git merge ...` you may get a message of 'Merge conflict...'. Do `git status` to see the conflicts, which you will see below a section 'Unmerged paths:'. Proceed to [solve the conflicts]().


### Merge remote branch into main branch

Remember that main is just a regular branch like the others, only that it is designated as the default branch of the repository.
Developers will create pull requests from their branches, in other words, that their branches are merged into main.

#### There are no conflicts

If there is no conflicts between main and the branch to be pulled from, just follow the instructions in the previous section.
There is only one strict rule here: `main` will always be the TARGET_BRANCH.

```
git fetch
git checkout main 
git pull origin main
```

Then merge the source branch into the target branch:
```
git merge origin/SOURCE_BRANCH
git push
```
This action is the same as creating and merging a pull request in GitHub, so you may as well do it directly on GitHub.


#### There are conflicts

When a pull request is created in GitHub, you can see inside the pull request if there are conflicts between the branches. Additionally, you will not be allowed to merge them through GitHub.

The only way to solve any conflict found in the pull request is by using `git` in a terminal.

#### Merging main branch into remote branch

When you merge main into a branch, you are updating that branch with all the new changes that main have (this is because, while you working on this branch, other branches were merged into main).

To avoid conflicts between your branch and main, you must update your branch with the latest changes from main so that you can adapt your work to those changes and when you finish your work on the branch, the final `push` have as few conflicts as possible.

Similar to when you merge a remote branch into main branch, there is one strict rule: `main` will always be the SOURCE_BRANCH.

```
git fetch
git checkout TARGET_BRANCH
git pull origin TARGET_BRANCH
```

Then merge the source branch into the target branch:
```
git merge origin/main
git push
```
