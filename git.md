Show information about your git repository:

    git status                  # State of files in your branch
    git branch                  # List branches
    git log                     # List commits

Get files

    git pull <repository>       # The default repository is 'origin'

Set files

    git push <repository>

Add files (stage)

    git add <file>              # Add <file> from working changes to staged changes
    git add .                   # Add all working changes to staged changes

Un-Add files (unstage)

    git reset HEAD <file>

Commit files

    git commit                  # Commit all staged files (will open editor message)
    git commit -m "<message>"   # Commit all staged files with <commit_message> as the message

Revert file

    git checkout <file>         # Revert <file> back to its original state

Change branch

    git checkout <branch>

Create branch

    git checkout -b <branch>

Other popular commands

    git rm                      # Remove file from git
    git show <commit>           # Show changes for a specific commit
    git stash                   # Push all working changes to a secret branch
    git stash pop               # Restore whatever was last stashed

## More ##

[Git Install](Git_Install)

[Git Configure (.gitconfig)](Git_Configure)

[Git Prompt](Git_Prompt)

[Git Aliases](Git_Aliases)
