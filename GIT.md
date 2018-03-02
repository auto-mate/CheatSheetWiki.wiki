# GIT
* [start new repository in directory](#start-new-repository-in-directory)
* [show a commit file in windows CMD](#show-a-commit-file-in-windows-cmd)
* [extract an old commit file in windows CMD](#extract-an-old-commit-file-in-windows-cmd)

### start new repository in directory

in selected directory run

    git init

### show a commit file in windows CMD

from git directory

    git show HEAD~0:"Filename"  

NB change from ~0 to ~1 for one version back etc...

### extract an old commit file in windows CMD

    git checkout Head~0 -- "Test Get"

NB change from ~0 to ~1 for one version back etc...