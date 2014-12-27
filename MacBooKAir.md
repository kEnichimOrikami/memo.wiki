### HomeBrewインストール

    MacbookAIr-2:~ crash$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    ==> This script will install:
    /usr/local/bin/brew
    /usr/local/Library/...
    /usr/local/share/man/man1/brew.1
    ==> The following directories will be made group writable:
    /usr/local/include
    /usr/local/lib
    ==> The following directories will have their group set to admin:
    /usr/local/include
    /usr/local/lib
    
    Press RETURN to continue or any other key to abort
    ==> /usr/bin/sudo /bin/chmod g+rwx /usr/local/include /usr/local/lib
    
    WARNING: Improper use of the sudo command could lead to data loss
    or the deletion of important system files. Please double-check your
    typing when using sudo. Type "man sudo" for more information.
    
    To proceed, enter your password, or type Ctrl-C to abort.
    
    Password:[管理者パスワード]
    ==> /usr/bin/sudo /usr/bin/chgrp admin /usr/local/include /usr/local/lib
    ==> /usr/bin/sudo /bin/mkdir /Library/Caches/Homebrew
    ==> /usr/bin/sudo /bin/chmod g+rwx /Library/Caches/Homebrew
    ==> Downloading and installing Homebrew...
    remote: Counting objects: 214249, done.
    remote: Compressing objects: 100% (56659/56659), done.
    remote: Total 214249 (delta 156372), reused 214249 (delta 156372)
    Receiving objects: 100% (214249/214249), 47.20 MiB | 213.00 KiB/s, done.
    Resolving deltas: 100% (156372/156372), done.
    From https://github.com/Homebrew/homebrew
     * [new branch]      master     -> origin/master
    HEAD is now at f3cb145 synscan: add 5.02 bottle.
    ==> Installation successful!
    ==> Next steps
    Run `brew doctor` before you install anything
    Run `brew help` to get started
    MacbookAIr-2:~ crash$


### Homebrewアップデート

    MacbookAIr-2:Library crash$ brew update
    Already up-to-date.
    MacbookAIr-2:Library crash$

#### wakeonlanインストール

    MacbookAIr-2:Library crash$ brew install wakeonlan
    ==> Downloading https://github.com/jpoliv/wakeonlan/archive/wakeonlan-0.41.tar.g
    ######################################################################## 100.0%
    ==> perl Makefile.PL
    ==> make
    🍺  /usr/local/Cellar/wakeonlan/0.41: 5 files, 28K, built in 5 seconds
    MacbookAIr-2:Library crash$

#### スクリプトエディッタ

    do shell script "wakeonlan 00:00:00:00:00:00"

アプリで保存(wol.app)してログイン項目に追加する

#### brewでPermission denied出た

    sudo chown -R ${USER} /usr/local

