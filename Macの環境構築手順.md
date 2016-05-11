## 1. 事前準備

### 1.1. Xcode Command Line Toolsをインストールする。

- Mac App StoreでXcodeをインストールする。
- https://developer.apple.com/downloads/ で`command line`で検索し、Xcodeに合ったバージョンのXcode Command Line Toolsをインストールする。

### 1.2. Appleの提供するJavaをインストールする。

http://support.apple.com/kb/DL1572

### 1.3. Homebrewをインストールする。

インストール方法は、公式サイト http://brew.sh/index_ja.html#install を参照。    
ターミナルは、Launchpad→その他に入っています。    
または、control+spaceでSpotlight検索を開き、「ter」とタイプすると表示されます。覚えておくと便利です。

### 1.4. GitHub Desktopをインストールする。

https://desktop.github.com

### 1.5. Node.jsのインストール

http://nodejs.org/ からインストール。

### 1.6. GraphicsMagickのインストール

```sh
$ brew install GraphicsMagick
```

### 1.7. WebStormのインストール

https://www.jetbrains.com/webstorm/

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

### 2.2. GitHub Desktopを起動する。

https://github.com/darumaya/darumaya.github.io にアクセスし、Clone in Desktop ボタンをクリックする。

### 2.3. 名前をつけてCloneする。

Clone As: には darumaya.github.io と入力する。

## 3. github-pages (∋ Jekyll) のインストール

### 3.1. Bundlerをインストールする。

```sh
$ sudo gem install bundler
```

### 3.2. github-pagesをインストールする。

```sh
$ bundle install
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
$ sudo npm install
```