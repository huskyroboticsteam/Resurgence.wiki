PY2020 Wiki Home

# Git Commands
### Git Terminology
Repository: The overall structure of the project. PY2020 is a repository.

Branch: A separate "work station", isolated from the rest. Master is the main branch; DO NOT push code directly to master.

Remote: Describes data that is stored online.

Local: Describes data that is only stored on your computer. 

Commit: One "update" to the code. Commits should be created at the end of a day, or when a specific task is finished.
## Getting data from Remote
`git fetch` - Pulls data from remote for this specific branch onto your machine, but does not update your code.

`git pull` - Git fetch, but it also updates your code as well. Necessary before pushing your code.

## Switching branches
`git fetch [branchname]` - Pulls the remote copy of the branch 

`git checkout [branchname]` - Switches to the local version of this branch. You may need to do a `git pull` after this to update the branch!

## Staging and pushing data
`git add [filename]` - Prepares the file for commit. You can use * to add all files, or `[path]/` to add all files which follow this path.

`git commit -m [message]` - Creates a commit of the files you have staged. The message should be phrased to fit the sentence "This commit will [message]", e.g. "Add method", "Remove extra code", "Create new file Foo.cpp"

`git push` - Pushes all commits you have to remote.