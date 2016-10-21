# huha-dotfiles

This is a repository with some dot files (files whose name starts with a dot (".") from my home directory that might be useful for other Linux users.

The license is Freeware [WTFPL](https://en.wikipedia.org/wiki/WTFPL).
Life is too short to care about legalese bullshit for stuff like this.

## Setup

Check out this repo and add edit the `.git/config` file in the checkout to include those options:

    [core]
        ...
        worktree = /home/myusername

    [status]
        showUntrackedFiles = no

Make sure to specify your home directory in the `worktree_` line.

**Do not use ~ or $HOME here**; 

git does not support that. 
You need to spell out the directory name completely!

This parameter means that it does not keep track of the files in the checkout directory, but in your home directory, so if you change any of the files in this repo in their original location, it will check the real thing at its real location, i.e. really $HOME/.zshrc, not wherever/src/huha-dotfiles/.zshrc.

The reason is that you don't want to clutter your home directory with the .git directory for this repo, much less any auxiliary files in that directory.

`showUntrackedFiles` tells the `git status` command to not complain about other files and directory in your home directory that are not checked into this repo.

## Usage

With the above setup, you can freely edit the files at their original location and use git commands in the repo checkout directory without either getting in the way of the other.

For example, I just edited my ~/.zsrhrc for demonstration purposes:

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
    @@ -47,6 +47,9 @@ export PAGER="less -s "
     export LESS="-i"
     export LESSHELP=/usr/local/lib/less.hlp
     
    +# Testing the huha-dotfiles repo
    +alias hello echo "Hello, world!"
     
     #
     # System stuff
    [sh @ balrog] ...~/src/huha-dotfiles 6 % ll
    total 12
    drwxrwxr-x  3 sh sh 4096 Oct 21 13:57 .
    drwxr-xr-x 10 sh sh 4096 Oct 21 14:29 ..
    drwxrwxr-x  8 sh sh 4096 Oct 21 14:31 .git
    [sh @ balrog] ...~/src/huha-dotfiles 7 % 

I could now check in that change with `git checkin -a` without ever copying a file around between the home directory and this `~/src/huha-dotfiles` checkout directory. Neat, huh?


## Tested environments

- openSUSE Tumbleweed
- Ubuntu 14.04 LTS
- Ubuntu 16.04 LTS

It will very likely also work on openSUSE 11.0 ... 13.2, but I couldn't guarantee it 100%.

## Notes about these dotfiles

### .config/user-dirs.dirs

This tells your desktop where your special directories for certain things are and to stop creating braindead useless directories like "Documents", "Music", "Pictures" or whatever in your home directory all the time because some morons at XDG decided it might be a good idea to clutter everybody's home directory with nearly a dozen directory that nobody in his right mind would ever create, thus mimicking Microsoft's braindead "MyDocuments", "MyMusic", "MyPictures", "MyWTF" stuff. Seriously, whoever came up with this should be shot.

When I want a subdirectory in my home directory, **I will fucking create one**. This is none of the desktop's business, much less after every login. KDE, Gnome, Xfce, **can you hear me?**

Adding insult to injury, downloaded files by default go to either ~/Desktop (WTF?!) or the home directory directly. They create a separate directory for everybody and his mother, but not for downloaded stuff. WTF?!

In my setup, downloads go to ~/tmp (because it's mostly temporary stuff that will get deleted soon), documents go to ~/doc (not ~/Documents - who wants to type a capital "D" in front and the long "uments" behind?), and I have special directories for music, photos and videos in a completely separate directory tree (you will have to adapt those). 

### .config/user-dirs.dirs

Set to English because I certainly do not want directory names translated on my desktop ("Mülleimer" for "trash") just because my locale environment is German. Yet another braindead idea where the solution is worse than the original problem (going off on a tangent, I'd like a serious chat with the morons who came up with the idea to translate shell, compiler and git messages to German - WTF?!).