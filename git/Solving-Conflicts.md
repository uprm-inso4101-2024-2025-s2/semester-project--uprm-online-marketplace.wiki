# Resolving conflicts

## Conflicts in a Pull Request

Creating a Pull Request (PR) means changes made in a branch are ready to be merged into `main`.
If there are no conflict between the branches, the PR will allow to automatically merge the changes.

However, if conflicts are found, the PR will not allow to make a merge with a message that conflicts need to be resolved, showing a list of the files that have conflicts.

These conflicts can be resolve only through the command-line.

### Resolving the conflicts

In the PR you only see that there is a conflict between the branches and the files that have conflicts.

1. [Merge main into the branch]()

The first step in resolving the conflicts is to merge main into the branch that have the conflict.

You will be notified of the conflict by `git`.

2. View what are the conflicts

Second step is to see what are the actual conflicts. You get this by:
```
git status
```

You will find the conflicts in the 'Unmerged paths:' section of the output.

3. Determine action to take per file

In `git status` you will see why a file is in conflict and was not merged.

If it says 'deleted by them', it means that the file was deleted in the source branch, in this case in main.

If it says 'modified', it means there were changes to that file in both branches and it does not knows which changes to keep.

4. Restore or remove files if needed.

If a file was deleted, check if it was deleted on accident or on purpose. If it was an accident, add the file back to the commit:
```
git add FILENAME
```

If a file was added, check if it was added on accident or on purpose. If it was an accident, remove the file in the commit:
```
git rm FILENAME
```

5. Manually merge modified files

A file marked as modified means that in the main branch the file had some changes, that same file in your branch also had some changes, and when a merge was attempted, the changes from both branches are in conflict with one another that an automatic merge was not possible, thus requiring manual merge.

An example of simple conflict in a modified file: in both branches there is a file `script.py`. In main, the file had only one line: `import sys`. In the branch, the file also had only one line: `# Todo: write a script.`

When a merge is attempted, the content of main/script.py and branch/script.py are different, even if the filename is the same. Git determined these two files cannot be merged, creating a conflict between the branches.

To manually merge the two files, open the file in a text editor.
Inside the file look for these markers: `<<<<<<<`, `=======` and `>>>>>>>`. Beside the marks < and > you will see HEAD and origin/main, these are the branches with conflicts. You can see which branch is HEAD by viewing the log:
```
git log -r HEAD
```
Press q to exit the log. In this case, HEAD the branch with the conflicts.

The text between the markers is where the conflict in the modified file is, and the text that needs to be edited.

As an example, all text between `<<<<<<< HEAD` and `=======` is text from branch/script.py, and all text between `=======` and `>>>>>>> origin/main` is text from main/script.py. all text that is above the marker `<<<<<<<` and below the marker `>>>>>>>` is text that is the same in both branches and must not be modified.

Once you find the markers, you need to decide what to do with the text to resolve the conflict.

There are 3 ways to solve the conflict:

1. Keep changes from HEAD

Delete all text `=======` and `>>>>>>> origin/main`.

2. Keep changes from origin/main

Delete all text `<<<<<<< HEAD` and `=======`.

3. Keep changes from both HEAD and origin/main (merge changes)

Delete the marker `=======` and start editing the text from both branches. When editing the text, make sure that all changes made makes sense and keeps the functionality of both branches intact. To do that, you must understand what each text do. Contact and ask the author of the text if you do not understand it.


Once you have finished merging the changes in the modified file, you can delete the lines of the markers: `<<<<<<< HEAD`, `=======` and `>>>>>>> origin/main`.

Keep in mind that there can be multiple conflicts in a single file.

Now save the file and you have finished merging the file.

Repeat this step for every modified file.

6. Add manually merged files to the commit

```
git add FILENAME
```

7. Check status of repository until all conflicts have resolved

Check with `git status` after every change and add, so that you can view your progress in resolving the conflicts.

8. Commit and push all changes

After resolving all conflicts, commit and push the changes you made to the remote branch.

```
git commit
git push
```

9. Verify the existing PR or create a new PR

After pushing the changes to the remote branch, check the PR on GitHub to see if now it can be merged with main. You should now see the 'Merge pull request' button.

Alternatively, you can close the PR and create a new one, which will have up-to-date changes.

If there is still conflicts between the branches, review the steps above to solve them.



## Branches cannot be merged even after solving all conflicts

In case that all conflicts are solved, but the branch cannot be merged into main, the next step is to rebase the branch.


(Will update soon with information on rebase.)
