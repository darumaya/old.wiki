## 1. 事前準備

### 1.1. XcodeをMac App Storeからインストールする。

http://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12

### 1.2. Appleの提供するJavaをインストールする。

http://support.apple.com/ja-jp/HT5559

### 1.3. Homebrewをインストールする。

インストール方法は、公式サイト http://brew.sh/index_ja.html#install を参照。    
ターミナルは、Launchpad→その他に入っています。    
または、control+spaceでSpotlight検索を開き、「ter」とタイプすると表示されます。覚えておくと便利です。

### 1.4. GitHub for Macをインストールする。

https://mac.github.com/

### 1.5. Xcode Command Linee Toolsをインストールする。

ターミナルで以下のコマンドを実行する。
```sh
$ xcode-select --install
```
インストールを確認するダイアログが出たら、"Install"を選択する。

### 1.6. Rubyの最新版のインストールが必要かも。

## 2. ローカルでサイトをビルドするためのツール群をインストールする。

### 2.1. Gemfileを作成する。

```sh
$ sudo gem install bundler
$ vi Gemfile
```

`i`で挿入モードに入り、以下を入力。escで抜ける。

```
source 'https://rubygems.org'
gem 'github-pages'
```
```sh
$ bundle install
...
Building nokogiri using packaged libraries.

Gem::Installer::ExtensionBuildError: ERROR: Failed to build gem native extension.

    /System/Library/Frameworks/Ruby.framework/Versions/2.0/usr/bin/ruby extconf.rb 
Building nokogiri using packaged libraries.
-----
libiconv is missing.  please visit http://nokogiri.org/tutorials/installing_nokogiri.html for help with installing dependencies.
-----
...
$ brew tap homebrew/dupes
$ brew libiconv
$ sudo chmod 775 /usr/local/share/man/man3
$ sudo chmod 775 /usr/local/lib/pkgconfig/
$ brew link --force libiconv
Linking /usr/local/Cellar/libiconv/1.14... 16 symlinks created
$ sudo gem install nokogiri -- --use-system-libraries=true --with-xml2-include=/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.10.sdk/usr/include/libxml2 --with-xslt-include=/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.10.sdk/usr/include/libxslt
Building native extensions with: '--use-system-libraries=true --with-xml2-include=/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.10.sdk/usr/include/libxml2 --with-xslt-include=/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.10.sdk/usr/include/libxslt'
...
1 gem installed
$ bundle install
...
-------------------------------------------------
Thank you for installing html-pipeline!
You must bundle Filter gem dependencies.
See html-pipeline README.md for more details.
https://github.com/jch/html-pipeline#dependencies
-------------------------------------------------
```