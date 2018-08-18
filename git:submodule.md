Update all submodules in this repo

    git submodule update --init --recursive

Add a submodule 

    git submodule add <repro_to_add> <name_in_your_repo>

Remove a submodule (git 1.8)

    git submodule deinit <name>
    git rm <name>
    git commit-m "Removed submodule "
    rm -rf .git/modules/<name>

Remove a submodule (< git 1.8)

    Remove the submodule directory
    Remove the record in `~/.git/config`
    Remove the record in ~/.gitmodules
    Remove the dir ~/.git/modules/<name>

Interesting Git aliases

    [alias]
      grab = fetch -p --recurse-submodules=yes
      sup = submodule update --init --recursive