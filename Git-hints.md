## Git tricks & tips
### Start coding
- Every time you start coding you should follow this workflow:
```
# Pull everything from all branches
git pull -a
# Check your selected branch
git branch
# Switch to your branch
git checkout your_branch
# Do your work and
git status
git add some_files
git commit -m "What you change"
git push
```
### Before making a Pull Request:
```
# Switch to master branch and pull
git checkout master
git pull
# Switch to your branch and update it
git checkout your_branch
git rebase master
```
### How to create, update and delete branches:
```
# If you want to create and switch to a new branch 
git checkout -b new_branch
# If you want to update your SELECTED branch from master after PULLING 
git rebase master
# If you want to delete your branch
git branch -d your_branch
```
### Useful tips:
```
# Rollback a commit you made on YOUR SELECTED branch
git revert commit_id
# Compare modified file
git diff your_file
```
  - [How to revert](https://stackoverflow.com/questions/4114095/how-to-revert-a-git-repository-to-a-previous-commit)
  - [Undoing a rebase](https://stackoverflow.com/questions/134882/undoing-a-git-rebase)
  - [Fork & PR Workflow](https://gist.github.com/Chaser324/ce0505fbed06b947d962)