# Windows7 で Cygwin + Ruby2.3 + Bundler + Selenium Webdriver(IE11) を利用する

## Cygwinインストール
- インストーラ利用
  - wget,gnupg いれとく

## apt-cygインストール
```
# -- 実行ファイルDL
# -- 公式版ではないリポジトリが最新なので注意
wget https://raw.github.com/kou1okada/apt-cyg/master/apt-cyg

# -- 実行権つける
chmod +x apt-cyg

# -- PATHの通った場所に移動
mv apt-cyg /usr/local/bin/

# -- update
apt-cyg update
```

## Rubyインストール
- apt-cyg利用
```
apt-cyg install ruby ruby-devel rubygems
apt-cyg install make gcc-core zlib zlib-devel libiconv libiconv-devel
apt-cyg install libffi6 libffi-devel
```
- 確認
```
ruby -v
gem -v
gem environment
```

## Bundlerインストール
- gem利用
```
gem install bundler
```

- 確認
```
bundler -v
```

## Selenium Webdriver
- 32bit版をDLしてPATHの通った場所に配置
  - Download version 3.8.0 for (recommended) 32 bit Windows IE
  - http://www.seleniumhq.org/download/

- PATH(例)
```
export PATH="$PATH:~/IEDriverServer_Win32_3.8.0"
```

- Gemfile
```
+ gem "selenium-webdriver" , "3.8.0"
```

- gemインストール
```
bundle install --path vendor/bundle
```

- proxy環境下では以下環境変数を追加設定
```
echo "export no_proxy="127.0.0.1" >> ~/.bashrc
```

## レジストリ設定
- Selenium WebdriverでIE11を操作すると以下エラーとなる
```
Unable to get browser (Selenium::WebDriver::Error::NoSuchWindowError)
```

- 回避のためレジストリを修正する
  - レジストリエディタを起動して以下キーを追加
  - https://github.com/seleniumhq/selenium-google-code-issue-archive/issues/6511
```
スタートメニュー > regedit.exe 

キー : HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\Microsoft\Internet Explorer\Main\FeatureControl\FEATURE_BFCACHE
名前 : iexplore.exe
種類 : REG_DWORD
データ : 0(初期値)
```