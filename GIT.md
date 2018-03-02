# GIT

* [status](#status)
* [start new repository in directory](#start-new-repository-in-directory)
* [add files pre commit](#add-files-pre-commit)
* [commit](#commit) 
* [show changed files](#show-changed-files)
* [show diff](#show-diff)
* [show a commit file in windows CMD](#show-a-commit-file-in-windows-cmd)
* [extract an old commit file in windows CMD](#extract-an-old-commit-file-in-windows-cmd)


### status

show any required add or commit
details on recovering pre changed file

    git status 

### start new repository in directory

in selected directory run

    git init
### add files pre commit

from git directory

    git add .

for ALL files or 

    git add <filename>   

for single file

### commit

e.g. an original commit

    git commit  -m "Original_Commit_or_Original_HEAD"

### show a commit file in windows CMD

from git directory

    git show HEAD~0:"Filename"  

NB change from ~0 to ~1 for one version back etc...
NB in "Bash" shows file contents in CMD shows comments and info

### show changed files

    git add -n .

then add if required

    git add  .

and commit if required

    git commit  -m "Second_Commit_New_HEAD"  

### extract an old commit file in windows CMD

    git checkout Head~0 -- "Test Get"

NB change from ~0 to ~1 for one version back etc...


### show diff

    git diff --name-only Head~2 Head~3

Or

    git diff  Head~2 Head~3

for detail