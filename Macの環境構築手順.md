## 1. 事前準備

### 1.1. XcodeをMac App Storeからインストールする。

http://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12

### 1.2. Appleの提供するJavaをインストールする。

http://support.apple.com/kb/DL1572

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
```sh
$ gcc
```
利用規約に同意する。

### 1.6. Node.jsのインストール

http://nodejs.org/ からインストール。

### 1.7. ImageMagickのインストール

```sh
$ brew install imagemagick
```
```sh
Error: The `brew link` step did not complete successfully
The formula built, but is not symlinked into /usr/local
Could not symlink share/man/man5/png.5
/usr/local/share/man/man5 is not writable.

You can try again using:
  brew link libpng
```
的なエラーが出たら、
```sh
$ sudo chmod 775 /usr/loca/share/man/man5
$ brew link libpng
```
それでもダメなら
```sh
$ sudo chown ****:admin /usr/loca/share/man/man5
$ brew link libpng
```
をやりまくる。(***はMacのユーザ名)

## 2. GitHubから、Webサイトをダウンロードする。

### 2.1. ディレクトリを作成する。

ターミナルを起動し、
```sh
$ cd ~
$ mkdir GitHub
$ cd GitHub
$ mkdir darumaya
$ cd darumaya
```

### 2.2. GitHub for Macを起動する。

https://github.com/darumaya/darumaya.github.io にアクセスし、Clone in Desktop ボタンをクリックする。

### 2.3. 名前をつけてCloneする。

Clone As: には darumaya.github.io と入力する。

## 3. github-pages (∋ Jekyll) のインストール

### 3.1. Gemfileを作成する。

Gemfileを作成する。
```sh
$ cd ~/GitHub/darumaya/darumaya.github.io
$ sudo gem install bundler
$ vi Gemfile
```
`i`で編集モードに入る。以下を入力。
```sh
source 'https://rubygems.org'
gem 'github-pages'
```
escでコマンドモードに入る。`:wq`と入力し、保存( **W** rite)して終了( **Q** uit)する。

### 3.2. github-pagesをインストールする。

```sh
$ bundle install
```
途中で以下のエラーメッセージが表示されて止まることがある。
```sh
Building nokogiri using packaged libraries.

Gem::Installer::ExtensionBuildError: ERROR: Failed to build gem native extension.

    /System/Library/Frameworks/Ruby.framework/Versions/2.0/usr/bin/ruby extconf.rb 
Building nokogiri using packaged libraries.
-----
libiconv is missing.  please visit http://nokogiri.org/tutorials/installing_nokogiri.html for help with installing dependencies.
-----
```
その場合は、brewでlibiconvを手動インストールする。
```sh
$ brew tap homebrew/dupes
$ brew install libiconv
$ sudo chmod 775 /usr/local/share/man/man3
$ sudo chmod 775 /usr/local/lib/pkgconfig/
$ brew link --force libiconv
Linking /usr/local/Cellar/libiconv/1.14... 16 symlinks created
```
さらに、gemでnokogiriを手動インストールする。
```sh
$ sudo gem install nokogiri -- --use-system-libraries=true --with-xml2-include=/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.10.sdk/usr/include/libxml2 --with-xslt-include=/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.10.sdk/usr/include/libxslt
Building native extensions with: '--use-system-libraries=true --with-xml2-include=/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.10.sdk/usr/include/libxml2 --with-xslt-include=/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.10.sdk/usr/include/libxslt'
...
1 gem installed
```
そして、github-pagesのインストールをやり直す。
```sh
$ bundle install
...
-------------------------------------------------
Thank you for installing html-pipeline!
You must bundle Filter gem dependencies.
See html-pipeline README.md for more details.
https://github.com/jch/html-pipeline#dependencies
-------------------------------------------------
```

## 4. その他のツールのインストール

### 4.1. lessのインストール

lessは、CSS(スタイルシート)をベースにした、より効率的な記法のこと。
lessをcssに変換するための、同名のlessというソフトをインストールする。
```sh
$ sudo npm install -g less
```

### 4.2. Gruntのインストール。

Gruntは、ファイルの更新を見はり、lessをCSSにコンパイルしたり、jpegを縮小したり、CSSやJavaScriptを圧縮したりするツール。
```
$ sudo npm install -g grunt-cli
```

### 4.3. その他のツールのインストール

`package.json`というファイルに、必要なファイルが記されている。それらのファイルをインストールする。
```sh
$ cd ~/GitHub/darumaya/darumaya.github.io
$ npm install
```