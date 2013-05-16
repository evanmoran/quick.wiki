Update all submodules in this repo

    git submodule update --init --recursive

Add a submodule 

    git submodule add <repro_to_add> <name_in_your_repo>

Interesting Git aliases

    [alias]
      grab = fetch -p --recurse-submodules=yes
      sup = submodule update --init --recursive