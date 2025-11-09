# Git Command

```javascript
// 1. git version.
 => git --version
 // 2. configure git.
 => git config --global user.name " Md Abdul Awal"
 => git config --global user.email "awal3web@gmail.com"
 => git config --global user.name// check name
 => git config --global user.email // check email
 // 3. Creating folder.
 => mkdir   folder name
 // 4. Change directory.
 => cd folder name  // move directory.
 => cd ... // to move previous directory.
 // 5. creating file with extention.
 => touch  fileName.ext
 // 6. open in code.
 => code . / open fileName.ext
 // 7. initialize git.
 => git init
 // 8.list the file on current working directory.
 => ls
 => ls -a //list with hidden  file.
 // 9. check the  current status directory
 => git status
 => git status --short // check status more compact way.
 // 10. staging file.
 => git add folder name //add only given file or folder name
 => git add --all or git add . // add all files and folder.
 => git add -A  //shorthand for git add --all.
 => git restor .//  restore modified
 => git restore folder name//  restore modified
 // 11. commit stagging file
 => git commit -m'commit message'
 => git commit -a -m 'commit message'// for directly  add and commit.
 // 12. view the history of commit.
  => git log
  => git log --oneline //to see more compact way.
 // 13. git help.
 => git help -all or git command -help
 // 14. creating git branch.
 => git branch branch name
 => git branch // see the branches.
 => git checkout branch Name //switch to the branch.
 => git checkout -b branch Name // create and switch directly.
 => git merge branch name //merge branches with the master or main.
 => git branch -d branch // delete branch.
 // 14. add remote repo as origin with local git repo
 =>git remote add origin [URL]
. =>git push --set-upstream origin master // to push master branch to default remote branch.
 // 15. to get all the changes history of tracked branch /repo of github to local git // git pull
 => git fetch origin
 => git log origin/master  //to check history
 => git diff origin/master // to difference between local and origin .
 => git merge origin/master // to merge master with /origin master
 // 16. to get all the changes history of tracked branches/repo of github to local git// git pull
 => git pull origin // combination of fetch and merge
 // 17. push changes to github //git push
 => git push origin
 // 18. pulling branch from github
 => git pull// get changes
 => git status//chceck status
 => git branch// check branch but will not show as expected but is available in github.
 => git branch -a //to see all local and remote branches
 => git branch -r // to seel only remote branches.
 => git checkout branch name// switch the branch
 => git pull // then show as expected result.
 //19 pushing branch to github
 => git checkout -b branch name
 => git push origin branch name
 // 20.git fork & clone
 => git clone [URL] //  fork repositories url to make clone of it.
 // 21. Configure Remote to clone .
 => git remote -v // check the remote
 => git remote rename origin upstream // rename the original origin remote.
 => git remote -v// check the remote again
 => git remote add origin [URL]
 => git remote -v //check the remote now
 // 22. push clone to github
 => git push origin
 // 23 Create git ignore
 touch .gitignore// creating ignore file
 *.log // ignore all .log files
 temp/  //ignore all files in any directory named temp
 // 24. git revert use to take previous commit and make it new commit
 git revert -HEAD --no-edit// to revert the latest commit --no-edit to skip commit message.
 // 25. reset is the command we use when we want to move the repository back to a previous commit, discarding all changes after it.
 git reset  uid93kf
 // 26.commit --amend is used to modify the most recent commit.This new commit replaces the latest commit entirely.
 git commit --amend -m'modified error'
```

# Git & Github

#### 1. What is Git?

Answer: Git is a distributed version control system that tracks changes in source code during software development.

#### 2. What is GitHub?

Answer: GitHub is a web-based platform that hosts Git repositories and provides collaboration features like pull requests, issues, and project management tools.

#### 3. What is a repository in Git?

Answer: A repository (repo) is a storage space where your project’s files and their revision history are stored.

#### 4. How do you initialize a Git repository?

Answer: Use git init to create a new Git repository.

#### 5. How do you clone a repository?

Answer: Use git clone <repository_URL> to create a local copy of a remote repository.

#### 6. What is a commit in Git?

Answer: A commit is a snapshot of your repository at a specific point in time, recording changes to the files.

#### 7. How do you create a new commit?

Answer: Use git add <file(s)> to stage changes and git commit -m "commit message" to commit them.

#### 8. What is a branch in Git?

Answer: A branch is a parallel version of a repository, used to work on different features or fixes without affecting the main codebase.

#### 9. How do you create a new branch?

Answer: Use git branch <branch_name> to create a new branch.

#### 10. How do you switch to a different branch?

Answer: Use git checkout <branch_name> to switch to a different branch.

#### 11. What is a pull request in GitHub?

Answer: A pull request is a method for contributing to a project by notifying others about changes you've pushed to a branch in a repository.

#### 12. How do you merge branches in Git?

Answer: Use git merge <branch_name> to merge changes from one branch into the current branch.

#### 13. What is a conflict in Git, and how do you resolve it?

Answer: A conflict occurs when changes in different branches interfere with each other. Resolve it by manually editing the conflicting files and committing the resolution.

#### 14. What does git pull do?

Answer: git pull fetches and merges changes from the remote repository to your local repository.

#### 15. What does git push do?

Answer: git push uploads local repository content to a remote repository.

#### 16. What is git fetch?

Answer: git fetch downloads changes from the remote repository but does not merge them into the local repository.

#### 17. How do you undo the last commit?

Answer: Use git revert <commit_hash> to create a new commit that undoes changes from a specific commit, or git reset --hard HEAD~1 to delete the last commit.

#### 18. What is the difference between git reset and git revert?

Answer: git reset undoes commits by moving the branch pointer backward, potentially rewriting history. git revert creates a new commit that reverses changes, preserving history.

#### 19. What is git stash?

Answer: git stash temporarily shelves changes in your working directory, allowing you to switch branches without committing unfinished work.

#### 20. How do you apply stashed changes?

Answer: Use git stash apply to reapply stashed changes or git stash pop to apply and remove the stashed changes from the stash list.

# Advacne Git & Github

#### 21. What is a Git rebase and how does it differ from a merge?

Answer: git rebase integrates changes from one branch into another by moving or "rebasing" the commits. Unlike git merge, which creates a merge commit, rebase rewrites the commit history.

#### 22. How do you handle a rebase conflict?

Answer: Resolve the conflicts manually in the files, then use git add <file> to stage the resolved files and git rebase --continue to proceed. Use git rebase --abort to cancel the rebase.

#### 23. What is the purpose of git cherry-pick?

Answer: git cherry-pick applies a specific commit from one branch into another branch, useful for applying bug fixes.

#### 24. How do you squash commits?

Answer: Use git rebase -i <commit_hash> and mark commits to be squashed with s (squash). This combines multiple commits into a single commit.

#### 25. What is the difference between git stash apply and git stash pop?

Answer: git stash apply reapplies stashed changes but keeps them in the stash list, while git stash pop reapplies and removes them from the stash list.

#### 26. How can you find a commit that introduced a bug?

Answer: Use git bisect to perform a binary search to find the commit that introduced the bug.

#### 27. What is a Git submodule?

Answer: A Git submodule allows you to include and manage a repository within another repository.

#### 28. How do you update a Git submodule?

Answer: Use git submodule update --remote to fetch and update the submodule to the latest commit from its remote repository.

#### 29. What is GitHub Actions?

Answer: GitHub Actions is a CI/CD service provided by GitHub to automate workflows for building, testing, and deploying code.

#### 30. How do you create a Git tag and what is it used for?

Answer: Use git tag <tag_name> to create a tag. Tags are used to mark specific points in history, often for releases.
