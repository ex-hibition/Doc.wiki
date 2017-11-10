# 概要
- Itamae,Serverspec 導入サーバの初期設定手順をまとめる
- 対象はCentOS6.7とする

# 初期設定
- yum epel リポジトリ追加
```
$ sudo yum -y install epel-release
```

- yum remi リポジトリ追加
```
$ sudo yum -y install http://rpms.famillecollet.com/enterprise/remi-release-6.rpm
$ sudo yum -y install yum-utils
```

# git インストール
- gitインストール
```
$ sudo yum -y install git
```

# ruby インストール
- 依存パッケージインストール
```
$ sudo yum -y install openssl-devel readline-devel zlib-devel libcurl-devel gcc
```

- rbenv インストール (clone)
```
$ cd /usr/local
$ sudo git clone https://github.com/sstephenson/rbenv.git rbenv
$ sudo mkdir rbenv/shims rbenv/versions 
```

- rbenv-default-gems インストール (clone)
```
$ cd /usr/local
$ sudo git clone https://github.com/sstephenson/rbenv-default-gems.git rbenv/plugins/rbenv-default-gems
```

- default-gems の設定
	- デフォルトでインストールしておきたいgemを指定する
```
$ sudo vi /usr/local/rbenv/default-gems
---
+bundler
+rbenv-rehash
---
```

- ruby-build インストール (clone)
```
$ cd /usr/local
$ sudo git clone https://github.com/sstephenson/ruby-build.git rbenv/plugins/ruby-build
```

- 環境変数設定
```
$ sudo vi /etc/profile.d/rbenv.sh
---
export RBENV_ROOT="/usr/local/rbenv"
export PATH="${RBENV_ROOT}/bin:${PATH}"
eval "$(rbenv init -)"
---
```

- 設定反映 (ここからはなぜか sudo だとうまくいかなかったので su -)
```
$ sudo su -
# source /etc/profile.d/rbenv.sh
```

- ruby のバージョン調べる
```
# rbenv install --list
```

- (ここでは最新安定版の) ruby2.4.0 をインストール
```
# rbenv install -v 2.4.0
```
- curlエラー (curl: (35) SSL connect error) が発生する場合
	- nss (Network Security Services) package をアップデートする
	- "参考URL":https://unix.stackexchange.com/questions/280548/curl-doesnt-connect-to-https-while-wget-does-nss-error-12286
```
# yum -y update nss
```

- 設定を再読込
	- `default-gems` で `rbenv-rehash` を指定した場合は不要
```
# rbenv rehash
```

- インストール済み ruby バージョン一覧を確認
```
# rbenv versions
```

- 新規にインストールした ruby を設定
```
# rbenv global 2.4.0
# rbenv local 2.4.0
```

- rubyバージョン確認
```
# ruby -v
```

## bundler インストール
- `default-gems` で `bundler` を指定した場合は不要
```
# gem install bundler
```

- sudo で 環境変数を引き継ぐ設定
```
# visudo
---
* コメントアウト
-Defaults    env_reset
+#Defaults    env_reset

* 新規追加
+Defaults   env_keep += "PATH"

* コメントアウト
-Defaults    secure_path = /sbin:/bin:/usr/sbin:/usr/bin
+#Defaults    secure_path = /sbin:/bin:/usr/sbin:/usr/bin
---
```

# Itamae インストール
- Gemfile 作成
```
# cd /usr/local
# mkdir itamae
# cd itamae
# bundle init
```

- Gemfile に itamae を追記
```
# vi Gemfile
---
+gem 'itamae'
---
```

- itamae インストール
```
# bundle install --path vendor/bundle	
```

- itamae インストール確認
```
# bundle list
```

- itamae バージョン確認
```
# bundle exec itamae version
```

## Itamae プラグインインストール
- itamaeプラグイン検索
```
# gem search itamae-plugin-resource-
```

- Gemfile に追記
```
# vi Gemfile
---
+gem 'itamae-plugin-resource-iptables'
---
```

- インストール
```
# bundle install --path vendor/bundle
```

# Serverspec インストール
- Gemfile に追記
```
# vi Gemfile
---
+gem 'serverspec'
+gem 'rake'
---
```

- serverspec インストール
```
# bundle install --path vendor/bundle    
```

- 初期設定
```
# bundle exec serverspec-init
```