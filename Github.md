### Wiki page on github!

### Reference
   We refers two videos here,
   - [video1](https://www.youtube.com/watch?v=VIBWdLLq9kQ)
   - [video2](https://www.youtube.com/watch?v=VIBWdLLq9kQ)

### Command used and its use

| command | Usage |
| ---- | ----|
| git clone | Type git clone and give origin link from repository -> Now we connected the GIT repository with VS Editor.|
| git status | git status to know the status of the file (untracked, added, deleted) |
| git add | Now the created new file is in untracked status-> type git add |       
| git commit | Type commit and give the commit message (-m new file created). It is used to commit(save) the file which is in staging(waiting) Area. |
| git push | Type git push origin main. It is used to push the changes towards git. Now we get the file in Git. similarly if we modify something in that file we use the same process add->commit->push. |
| git init | It is used to get the .git file in the Library for new repositories. |
| git remote add origin | It used to add a remote repository to your local Git repository. |
| git branch -a | It is used to know the name of the branches (main, master, or other created branches) available to push or pull. |
| git branch -M main | It is used to change the branch from to another. |
| git checkout branch name | It is used to enter the wanted branch. Branch name = wanted branch. Similarly we can use these commands to pull the changes from git to Vs editor. |
| git diff 'branch name' | It gives the difference between the 'branch name' with 'main' branch(where we are now in) |
| git merge 'branch name' | To merge the 'branch name' with main branch. |
| pull request | If we don't have access for main repository. In that time we rise the pull request (notification) to BOSS(who has access for main) to add the changes to main branch. |
| Select pull request tab | It is done at github page-> new pull request-> select the branch which you want to merge with main-> click create pull request-> create pull request. Then he will merge the branch with main. |
| git branch 'branch name'  | Is used to create new branches for main branch. |
| merge conflict: | If we have two branches under main branch. (eg: In main city:none, In branch1 city:bangalore, In branch2 city:chennai) Now we are going to merge two branches with main. what will the main take bangalore or chennai. This is called conflict. now rise pull request from branch1 to main. now there is no conflict. So it changed to bangalore. Now rise the pull request from branch2 to main. Now the git get confused. Click Resolve conflicts. set what e want.-> mark as resolved-> commit merge. Then BOSS will merge the branch with main.|
| git pull origin main | This is used to pull the changes from branch1 to branch2 . |
| git rebase | Automatically take the commits in current working branch and apply to head branch. |
| git stash | while changes done by more than one, less preference file can move to stash (like RecycleBin). |
| git stash pop | can be retrive the files in stash bin. |
| git log | will list all commits we did. |
| git diff | will diffentiate the files before and after change. |
| git reset | to unstage the last commit. | 

For more Reference [Goto](https://education.github.com/git-cheat-sheet-education.pdf)