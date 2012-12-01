Update all submodules in this repo

    git submodule update --init --recursive

Add a submodule 

    git submodule add git://github.com/evanmoran/.files.git <name_in_your_repo>

Interesting Git aliases

    [alias]
      grab = fetch -p --recurse-submodules=yes
      sup = submodule update --init --recursive