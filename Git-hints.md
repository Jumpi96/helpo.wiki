## Git tricks & tips
### Links
  - [How to revert](https://stackoverflow.com/questions/4114095/how-to-revert-a-git-repository-to-a-previous-commit)
  - [Undoing a rebase](https://stackoverflow.com/questions/134882/undoing-a-git-rebase)
  - [Fork & PR Workflow](https://gist.github.com/Chaser324/ce0505fbed06b947d962)
  - [Closing issues using keywords](https://help.github.com/articles/closing-issues-using-keywords/)
  - For future projects: [A successful git branching model](https://nvie.com/posts/a-successful-git-branching-model/)
### Resolving conflicts
Supongamos que necesito actualizar mi branch `US-nnn` con los últimos commits de `master`. Pasos:
1. Pullear mi branch `US-nnn` y `master`:
  - `git checkout master && git pull`
  - `git checkout US-nnn && git pull`
2. Pasarme a mi branch y hacer merge:
  - `git checkout US-nnn && git merge master`
3. Resolver conflictos desde VSCode:
  - `git status`
  - Ver en donde dice en rojo _**"both modified"**_
    - Ctrl+Click al archivo, ir al marcador de conflicto (muchos <<<) y hacer click en la acción justo por encima del marcador.
    - Se puede aceptar el cambio local, el _incoming_ o ambos
4. Habiendo resuelto todos los conflictos _(guardar los archivos editados)_, hacerles `git add`, `git commit` y `git push` como siempre.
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
# Compare modified file
git diff your_file
```