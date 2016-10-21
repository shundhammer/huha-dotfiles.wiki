# huha-dotfiles

This is a repository with some dot files (files whose name starts with a dot (".") from my home directory that might be useful for other Linux users.

The license is Freeware [WTFPL](https://en.wikipedia.org/wiki/WTFPL).
Life is too short to care about legalese bullshit for stuff like this.

## Usage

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