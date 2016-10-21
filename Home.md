# huha-dotfiles

This is a repository with some dot files (files whose name starts with a dot (".") from my home directory that might be useful for other Linux users.

The license is Freeware [WTFPL](https://en.wikipedia.org/wiki/WTFPL).
Life is too short to care about legalese bullshit for stuff like this.

## Usage

Check out this repo and add edit the `.git/config file` in the checkout to include those options:

    [core]
        ...
        worktree = /home/myusername

    [status]
        showUntrackedFiles = no

Make sure to specify your home directory in the `worktree_ line`. 
**Do not use ~ or $HOME here**; git does not support that. 
You need to spell out the directory name completely!

This parameter means that it does not keep track of the files in the checkout directory, but in your home directory, so if you change any of the files in this repo in their original location, it will check the real thing at its real location, i.e. really $HOME/.zshrc, not wherever/src/huha-dotfiles/.zshrc.

The reason is that you don't want to clutter your home directory with the .git directory for this repo, much less any auxiliary files in that directory.

`showUntrackedFiles` tells the `git status` command to not complain about other files and directory in your home directory that are not checked into this repo.
