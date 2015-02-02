Welcome to the appSec wiki!

**The way to contribute your local code to remote code base:**

Welcome to Git (version 1.9.4-preview20140611)

Run 'git help git' to display the help index. Run 'git help ' to display help for specific commands.

xiaorhu@WIN-7V4G236984E ~/Desktop/GITBase $ _**git clone https://github.com/iamfeng/appSec**_ Cloning into 'appSec'... remote: Counting objects: 3, done. remote: Total 3 (delta 0), reused 3 (delta 0) Unpacking objects: 100% (3/3), done. Checking connectivity... done.

xiaorhu@WIN-7V4G236984E ~/Desktop/GITBase $ **ls **AppTest appSec

xiaorhu@WIN-7V4G236984E ~/Desktop/GITBase $** cd appSec/**

xiaorhu@WIN-7V4G236984E ~/Desktop/GITBase/appSec (master) $ ls README.md

xiaorhu@WIN-7V4G236984E ~/Desktop/GITBase/appSec (master) $ _**vim xiaorhu.txt**_

$ git status On branch master Your branch is up-to-date with 'origin/master'.

Untracked files: (use "git add ..." to include in what will be committed)

    xiaorhu.txt
nothing added to commit but untracked files present (use "git add" to track)

xiaorhu@WIN-7V4G236984E ~/Desktop/GITBase/appSec (master) $_** git add xiaorhu.txt**_

xiaorhu@WIN-7V4G236984E ~/Desktop/GITBase/appSec (master) $ _**git commit -am "xiaori commit a file"**_ [master 081e2bd] xiaori commit a file 1 file changed, 1 insertion(+) create mode 100644 xiaorhu.txt

xiaorhu@WIN-7V4G236984E ~/Desktop/GITBase/appSec (master) $ git status On branch master Your branch is ahead of 'origin/master' by 1 commit. (use "git push" to publish your local commits)

nothing to commit, working directory clean

xiaorhu@WIN-7V4G236984E ~/Desktop/GITBase/appSec (master) $ _**git push https://github.com/huxiaori/appSec.git**_ warning: push.default is unset; its implicit value is changing in Git 2.0 from 'matching' to 'simple'. To squelch this message and maintain the current behavior after the default changes, use:

git config --global push.default matching

To squelch this message and adopt the new behavior now, use:

git config --global push.default simple

When push.default is set to 'matching', git will push local branches to the remote branches that already exist with the same name.

In Git 2.0, Git will default to the more conservative 'simple' behavior, which only pushes the current branch to the corresponding remote branch that 'git pull' uses to update the current branch.

See 'git help config' and search for 'push.default' for further information. (the 'simple' mode was introduced in Git 1.7.11. Use the similar mode 'current' instead of 'simple' if you sometimes use older versions of Git)

_**Username for 'https://github.com': huxiaori Password for 'https://huxiaori@github.com': **_Counting objects: 4, done. Delta compression using up to 4 threads. Compressing objects: 100% (2/2), done. Writing objects: 100% (3/3), 285 bytes | 0 bytes/s, done. Total 3 (delta 0), reused 0 (delta 0) To https://github.com/huxiaori/appSec.git c13330c..081e2bd master -> master