It is _very_ common to configure your `~/.gitconfig` file. Here are the essential ones:

Personal info:

    [user]
      name = Your Name
      email = you@example.com

Add color:

    [color]
      ui = auto

Improved log:

    [alias]
      log2 = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative
