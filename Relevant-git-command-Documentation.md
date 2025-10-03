# Here are some important git command to always have at hand:

### BEST 10
* **git clone \<https://name-of-the-repository-link>**   
* **git checkout <name-of-your-branch>**   
* **git status**   
* **git add .**   
* **git commit -m "commit message"**   
* **git push <remote> <branch-name>**   
* **git pull**   
* **git log --oneline**   
* **git revert**   
* **git merge**


 ### Basics
> * **git init :** Initialize a new Git repository in your project folder.
> * **git clone "\<repo-url>" :** Download (clone) a remote repository to your computer.
> * **git status :** Show the state of your repo (changes, staged files, branch).
> * **git add "\<file>" :** Stage a file for commit.
> * **git add . :** Stage all files for commit.
> * **git commit -m "message" :** Save a snapshot of staged changes with a message.
> * **git log :** Show commit history.
> * **git diff :** Show unstaged changes.
> * **git diff --staged:**  Show changes that are staged but not committed yet.

### Branches
> * **git branch :** List all branches(current branch has *).  
> * **git branch \<branch_name> :** Create a new branch
> * **git checkout <branch_name> :** Switch to another branch. 
> * **git checkout -b <branch_name> :** Creates and switch to a new branch (branch_name). 
> * **git merge <branch> :** Merge another branch into the current one
> * **git branch -d <branch> :** Delete a branch (if already merged)

### Remote Repository

> * **git remote -v →** Show which remote repositories are linked.

> * **git remote add origin \<url> →** Connect your local repo to a GitHub repository.

> * **git push -u origin main →** Push your main branch to GitHub for the first time.

> * **git push →** Upload committed changes to GitHub.

> * **git pull →** Download and merge the latest changes from GitHub.

> * **git fetch →** Download changes from GitHub but do not merge them automatically

### Fix Mistakes

> * **git checkout -- <file> →** Undo local changes to a file (restore to last commit).

> * **git reset <file> →** Unstage a file but keep your changes in the working directory.

> * **git reset --hard →** Reset everything to the last commit (⚠️ this deletes changes).

> * **git revert <commit-hash> →** Create a new commit that undoes a specific commit.

> * **git clean -fd →** Delete all untracked files and directories (⚠️ permanent).

### Stashing 

> * **git stash →** Temporarily save uncommitted changes.

> * **git stash pop →** Restore the most recently stashed changes.

> * **git stash list →** Show all stashes.

### Collaboration / Best Practices

> * **git pull origin main →** Get the latest updates from the main branch.

> * **git push origin <branch-name> →** Push a branch to GitHub.

> * **git merge main →** Merge the latest main into your current branch.

> * **git rebase main →** Reapply your commits on top of the latest main branch (clean history).