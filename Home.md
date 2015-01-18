## 環境構築 -rubyとrailsを入れるまで-

#### Install rbenv
rubyのバージョンを管理できるrbenvを使ってrubyを入れる
これを使うとrubyのバージョン切り替えを簡単にできる
```bash
 $ brew update
 $ brew install rbenv ruby-build
 $ echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
 $ source ~/.bash_profile
```

#### Install ruby
rubyをrbenvを使ってインストール
versionは`2.0.0-p598`で統一しておく
```bash
$ rbenv install -l # 2.0.0-p598があるかをチェック
$ rbenv install 2.0.0-p598 # 上で探した2.0.0-598をinstall
$ rbenv rehash
$ rbenv global 2.0.0-p598 # 上で指定した2.0.0-p98を入力
$ ruby -v # 2.0.0-p598が表示されることを確認
```

#### Install pow
powは設定が不要なRails & Rackサーバ
railsアプリの動作確認が楽になる
```bash
 $ gem install powder
 $ rbenv rehash
 $ powder install
```

#### Install gem
必要最低限なgemをインストール
gemとはrubyのライブラリを依存関係を解決してインストールしてくれるツール
```bash
 $ gem install bundler
 $ gem install rails
 $ rbenv rehash
```

#### Install rails application
https://github.com/nonotakujet/doyanavi
に記載したREADME.mdの手順を実行して、railsを動かす

#### Install doyanavi

