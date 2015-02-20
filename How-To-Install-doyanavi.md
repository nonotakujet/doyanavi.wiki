## Install ruby and rails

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

## Install doyanavi

#### Clone this repository
```bash
git clone https://github.com/nonotakujet/doyanavi.git
```

#### Install dependence gem files
`./Gemfile`に設定したgemファイルをInstallする
```bash
cd doyanavi
bundle install --without production
```

#### Create DB Table
```bash
bundle exec rake RAILS_ENV=development db:migrate
```

### Insert CSV Data
```bash
bundle exec rake db:seed_fu
```

#### Start Server
```bash
rails server
```

---

Access to `http://localhost:3000`

無事railsのページが表示されたらok


