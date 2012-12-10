Setup with Clone:

    git clone <git_repro_address>    # Initialize repro (must already exist)

Setup manually:

    git config --global user.name <name>
    git config --global user.email <email>
    git init
    touch README.md
    git add .
    git commit -m 'Initial commit'
    git remote add origin https://github.com/<username>/<project>.git

Information:

    git status                       # State of files in your branch
    git branch                       # List branches
    git log                          # List commits

Syncing:

    git fetch                        # Get changes but don't merge them (first half of pull)
    git pull [repo]                  # Pull changes from repro (default: origin)
    git pull --rebase [repo]         # Pull and rebase from repro (default: origin)
    git push [repo]                  # Push changes to repo (default: origin)
    git merge <branch>               # Merge from a branch to current branch

Commiting: 

    git add <file>                   # Add <file> from working changes to staged changes
    git add .                        # Add all working changes to staged changes
    git reset HEAD <file>            # Un-Add <file> from stage changes 
    git commit                       # Commit all staged files (will open editor message)
    git commit -m "<message>"        # Commit all staged files with <message>
    git checkout <file>              # Revert <file> back to its original state (warning: can loose work)

Branches

    git checkout <branch>            # Change branch
    git checkout -b <branch>         # Create branch
    git branch -d <branch>           # Delete local branch
    git push origin -d <branch>      # Delete remote branch

Other popular commands

    git rm                      # Remove file from git
    git show <commit>           # Show changes for a specific commit
    git stash                   # Push all working changes to a secret branch
    git stash pop               # Restore whatever was last stashed
