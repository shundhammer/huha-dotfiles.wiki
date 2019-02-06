## Warning

**This setup will overwrite the corresponding files in your home directory.**

Do not use this unless you are sure you want that.

Also, before you do that, make sure to create your own fork of this repository on GitHub so you can change and check in things like your paths, name and e-mail address.

## Setup

Check out this repo and edit the `.git/config` file in the checkout to include those options:

    [core]
        ...
        worktree = /home/myusername

    [status]
        showUntrackedFiles = no

Make sure to specify your home directory in the `worktree` line.

**Do not use ~ or $HOME here**; git does not support that. 
You need to spell out the directory name completely!

This parameter means that it does not keep track of the files in the checkout directory, but in your home directory, so if you change any of the files in this repo in their original location, it will check the real thing at its real location, i.e. really $HOME/.zshrc, not wherever/src/huha-dotfiles/.zshrc.

The reason not to simply use a ~/.git directory is that you don't want to clutter your home directory with the .git directory for this repo, much less any auxiliary files in that directory.

`showUntrackedFiles` tells the `git status` command to not complain about other files and directories in your home directory that are not checked into this repo. Notice that this setting only affects this repo, not everything you do with Git.



## Usage

With the above setup, you can freely edit the files at their original location and use git commands in the repo checkout directory without either getting in the way of the other.

For example, I just edited my ~/.zshrc for demonstration purposes:

    [sh @ balrog] ...~/src/huha-dotfiles 3 % vi ~/.zsrhrc
    
    ...editing...
    
    [sh @ balrog] ...~/src/huha-dotfiles 4 % git status                        
    On branch master
    Changes not staged for commit:
      (use "git add <file>..." to update what will be committed)
      (use "git checkout -- <file>..." to discard changes in working directory)
    
            modified:   ../../.zshrc
    
    no changes added to commit (use "git add" and/or "git commit -a")
    [sh @ balrog] ...~/src/huha-dotfiles 5 % git diff
    diff --git a/.zshrc b/.zshrc
    index de4a82a..644aa39 100644
    --- a/.zshrc
    +++ b/.zshrc
    @@ -47,6 +47,8 @@ export PAGER="less -s "
     export LESS="-i"
     export LESSHELP=/usr/local/lib/less.hlp
     
    +# Testing the huha-dotfiles repo
    +alias hello echo "Hello, world!"
     
    [sh @ balrog] ...~/src/huha-dotfiles 6 % ll
    total 12
    drwxrwxr-x  3 sh sh 4096 Oct 21 13:57 .
    drwxr-xr-x 10 sh sh 4096 Oct 21 14:29 ..
    drwxrwxr-x  8 sh sh 4096 Oct 21 14:31 .git
    [sh @ balrog] ...~/src/huha-dotfiles 7 % 

I could now check in that change with `git checkin -a` without ever copying a file around between the home directory and this `~/src/huha-dotfiles` checkout directory. Neat, huh?

## Caution

**Do not use `git clean`** (or even worse, `git clean -dfx`) in the checkout directory of this repo: This would remove everything except the files in that repo from your home directory.