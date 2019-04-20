# `Git`ing Started!

We will follow a very simple procedure to maintain our repository. 
Open a terminal and got to a desired location to download the repository using:
```
git clone https://github.com/anikde/Combined-project.git
```

Originally the repository had only one branch: `master`. We would like to keep this branch as stable, bug-free and ready to use. That means we will develop our code on a separate branch and once the code is bug-free, tested and ready, we will merge that into `master` branch.

To see all branches, local (your pc) and remote (github), go to the project root directory (on terminal) and use:
```
git branch -a
```
The branch that starts with an `*` and is usually green in color, is your current working branch. Initially the `master` branch should be the working branch.
The `-a` displays all branches - local and remote. If you do not use `-a`, it displays only the local branches.

Now, to get the new branch from remote (github) :
```
git fetch --all
git checkout <branch-name>
```
You can verify if you got a new local branch by `git branch`. You might notice that the working branch is now `<branch-name>`. You may switch to a different working branch by `git checkout <branch-name>`, eg: `git checkout master`.

___

Once you have a local branch, you can update it using `git pull`. You may update all local branches (instead of only the current working branch) by `git pull --all`.

After completing your code (or even midway), you may want to commit your code to git to save your progress. To see the files you modified/created, use `git status`.

Stage files to be committed.
* `git add fileName` to add a specific file to stage
* `git add .` to add file changes (new and modified) in current directory to stage
* `git add -A` to add all file changes (new, modified and deleted) to stage


You can use `git add` multiple times and check using `git status`. 
You can remove a file from stage using `git reset fileName` or clear the stage using `git reset`.

Once the files in the staging area is ready, we commit them.

```
git commit -m "a meaningful message to understand the contribution in that commit"
```
If you check `git status`, it should be clear of the files you staged.

Now, update the remote repository at github: `git push`

Check all commits using `git log`

