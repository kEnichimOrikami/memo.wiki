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

#### nodeインストール(npm)

    MacbookAIr-2:local crash$ brew install node
    ==> Downloading https://downloads.sf.net/project/machomebrew/Bottles/node-0.10.3
    ######################################################################## 100.0%
    ==> Pouring node-0.10.35.yosemite.bottle.tar.gz
    ==> Caveats
    If you update npm itself, do NOT use the npm update command.
    The upstream-recommended way to update npm is:
      npm install -g npm@latest
    ==> make uninstall
    ==> make install
    ==> Summary
    🍺  /usr/local/Cellar/node/0.10.35: 2132 files, 22M
    MacbookAIr-2:local crash$ node -v
    v0.10.35

#### cordovaインストール

    MacbookAIr-2:local crash$ npm install cordova -g
    npm WARN engine npm@1.3.4: wanted: {"node":">=0.6","npm":"1"} (current: {"node":"0.10.35","npm":"2.1.14"})
    /usr/local/bin/cordova -> /usr/local/lib/node_modules/cordova/bin/cordova
    cordova@4.1.2 /usr/local/lib/node_modules/cordova
    ├── underscore@1.7.0
    ├── q@1.0.1
    ├── nopt@3.0.1 (abbrev@1.0.5)
    └── cordova-lib@4.1.2 (osenv@0.1.0, properties-parser@0.2.3, bplist-parser@0.0.6, mime@1.2.11, semver@2.0.11, unorm@1.3.3, shelljs@0.3.0, dep-graph@1.1.0, rc@0.5.2, xcode@0.6.7, elementtree@0.1.5, npmconf@0.1.16, glob@4.0.6, d8@0.4.4, npm@1.3.4, plist@1.1.0, tar@1.0.2, request@2.47.0, cordova-js@3.7.2)

#### ios-ismインストール(cordovaコマンドがiosアプリを実行するおt機、iOSシミュレータをコマンドラインから扱うためのツール)

    MacbookAIr-2:~ crash$ brew install ios-sim
    ==> Downloading https://github.com/phonegap/ios-sim/archive/3.0.0.tar.gz
    ######################################################################## 100.0%
    ==> Patching
    ==> /System/Library/Frameworks/Ruby.framework/Versions/2.0/usr/bin/rake install
    🍺  /usr/local/Cellar/ios-sim/3.0.0: 4 files, 96K, built in 16 seconds


#### jenkinsインストール

    MacbookAIr-2:~ crash$ brew install jenkins
    ==> Downloading http://mirrors.jenkins-ci.org/war/1.595/jenkins.war
    ######################################################################## 100.0%
    ==> Patching
    ==> Caveats
    Note: When using launchctl the port will be 8080.

    To have launchd start jenkins at login:
        ln -sfv /usr/local/opt/jenkins/*.plist ~/Library/LaunchAgents
    Then to load jenkins now:
        launchctl load ~/Library/LaunchAgents/homebrew.mxcl.jenkins.plist
    Or, if you don't want/need launchctl, you can just run:
        jenkins
    ==> Summary
    🍺  /usr/local/Cellar/jenkins/1.595: 4 files, 65M, built in 4.3 minutes

    jekinsをhomebrewでアップデートすると起動ファイルも更新されてしまうのでシンボリックリンクを張るのではなくコピーを ~/Library/LaunchAgents/homebrew.mxcl.jenkins.plist に置くため以下を実行する。

    MacbookAIr-2:~ crash$ cp -p /usr/local/opt/jenkins/*.plist ~/Library/LaunchAgents

    サーバの起動コマンドのカスタマイズ

    ~/Library/LaunchAgents/homebrew.mxcl.jenkins.plist を編集し、起動時のパラメータを指定する。

    起動引数: https://wiki.jenkins-ci.org/display/JENKINS/Starting+and+Accessing+Jenkins

    変更例

    ~/Library/LaunchAgents/homebrew.mxcl.jenkins.plist
    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
    <plist version="1.0">
      <dict>
        <key>Label</key>
        <string>homebrew.mxcl.jenkins</string>
        <key>ProgramArguments</key>
        <array>
          <string>/usr/bin/java</string>
          <string>-Xms512m</string>
          <string>-Xmx1024m</string>
          <string>-XX:MaxPermSize=128m</string>
          <string>-Dfile.encoding=utf-8</string>
          <string>-jar</string>
          <string>/usr/local/opt/jenkins/libexec/jenkins.war</string>
          <string>--httpListenAddress=127.0.0.1</string>
          <string>--httpPort=5959</string>
        </array>
        <key>RunAtLoad</key>
        <true/>
      </dict>
    </plist>

    自動起動の設定

    以下を実行しておく。

    launchctl load ~/Library/LaunchAgents/homebrew.mxcl.jenkins.plist

    自動起動の解除

    launchctl unload ~/Library/LaunchAgents/homebrew.mxcl.jenkins.plist
    launchctlで再起動したり

    自動起動が設定済みであれば以下のコマンドを利用できる。

    launchctl stop homebrew.mxcl.jenkins
    launchctl start homebrew.mxcl.jenkins

### Firefoxプラグインインストール

* firepath
* Favorites (Selenium IDE) 2.0) -- テストスイートの読み込み・切り替えが簡単にできます。
* Implicit Wait -- タイミング依存のエラーを減らしてくれる
** Highlight Elements -- 操作中の画面要素をハイライト
* File Logging -- テスト実行時のログをファイルに保存
* ScreenShot on Fail -- テスト失敗時の画面キャプチャを保存
* Test Results -- テストの実行結果をファイルに保存(HTML)
* Power Debugger -- テストが失敗した瞬間に実行を停止
* SelBlocks (for Selenium IDE) 2.0.1 -- Selenium IDEでループを使う