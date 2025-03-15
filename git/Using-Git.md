# How to use Git

Git is a [command-line](https://git-scm.com/book/en/v2/Getting-Started-The-Command-Line) version control program.
```
git --version
```
It is executed from a terminal: Terminal in macOS, Command Prompt or PowerShell in Windows, any terminal in Linux.
Both VS Code and Android Studio have terminals.

Some terminology:

remote repository - the repository of the project located on GitHub.

remote branch - a branch of the project located in GitHub.

working copy - a copy of the remote repository, it is located on your computer after you `clone` it.

local branch - a copy of a remote branch, it is located on your computer and you access it by 'checkout' that branch.

## The workflow for using git is as follow:

1. Clone the repository.

You clone the repository only once if you will work with all branches in the same working copy.
Or you clone the repository multiple times with different names if you want to have a working copy for each branch separately.
Creating separate working copies for each branch can help avoid making accidental pushes to wrong branch.
```
git clone URL
```
2. Create a branch to work on.

While you can create branches with `git`, it is easier to create branches directly in GitHub.

_instructions for creating branches in GitHub_

3. Go inside the project root directory and fetch the latest changes from the remote repository.

```
git fetch
```
This command gets all changes made in the remote repository, but does not merges them with the local working copy. This includes any new branches.

4. Checkout the branch you will work with.

When you clone the repository, by default you will be on the `main` branch. To view in which branch your working copy is:
```
git branch
```
A list of branches is displayed, and your current branch is marked by a `*`. Initially only `main` is displayed, meaning that your working copy is in the 'main' branch and all files you see are from 'main'. File added to the remote repository

To change to `BRANCH_NAME`:
```
git checkout BRANCH_NAME
```

Now you are on `BRANCH_NAME`.
When you checkout to a branch, you create the branch in the working copy and switch to it, that is, all files you see now are from `BRANCH_NAME` branch. This is a copy of the remote branch of the same name
If you `git branch` again, the list of branches is updated and `BRANCH_NAME` is now marked with `*`.
Note that this branch will not have any new changes made in the remote branch. You will have to [update the branch]() to get latest changes from remote branch.

5. Make all necessary changes.
Create and add new files, modify existing files, delete files, etc.

When deleting files, it is better to use:
```
git rm FILE_TO_REMOVE
```
This way the change is automatically tracked.

7. Constantly check the status of your working copy.
It is recommended that you check the status with:
```
git status
```
This will let you know which files are tracked, which are not, and more.
Do check the status everytime you make a change so you know what needs to be done next and can fix things as needed.

6. Add files that were created and modified.
Any change you make must first be tracked before being committed.
This is done by adding all files modified with:
```
git add FILE01 FILE02 ... FILENN
```

7. Commit changes to your working copy.
If you set up git to use the .gitmessage file in the repository, you will be asked to edit the message of the commit when you:
```
git commit
```
Else, you need to list all files that are tracked and will be committed.

8. Push changes to remote branch.
Put the changes you made to the remote branch.
```
git push
```
Conflicts may occur and you must solve them first when notified.
More on [solving conflicts here]().

9. Create a pull request on GitHub.



## Updating your working copy

If you and another team member are working in the same branch, at some point your local branch will be out of sync with the remote branch because the remote branch now have changes pushed by your team member.
Before pushing your changes to the remote branch, you have to update your local branch. This is done with:
```
git fetch
git checkout BRANCH_NAME
git pull
```

Once you pull, the local branch is updated with changes from the remote branch and you will be notified if there is any [conflict]().

If there is no conflict when you `pull`:



If there is conflict, you will be notified of 'divergent branches' or similar and must resolve the conflict.

First, check the differences between local and remote branches.
```
git diff BRANCH_NAME origin/BRANCH_NAME
```

This will let you know all conflicts found.
Trying to [merge]() will also notify of conflicts.

```
git checkout BRANCH_NAME
git merge origin/BRANCH_NAME
```

Resolve all conflicts by modifying the affected files and commit all changes made.
Once resolved and committed, `push` all changes to remote branch.
