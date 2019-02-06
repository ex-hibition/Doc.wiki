## 概要
- AWS環境にRDSでOracleを利用するための初期設定手順

## DBインスタンス作成
- AWSコンソールのAmazon RDSメニューから作成

## Oracle Client導入
### 導入環境
- macOS Mojave 10.14.1

### Oracle Client
- OTNからバイナリファイルをダウンロード

```
instantclient-basic-macos.x64-12.2.0.1.0-2.zip
instantclient-sqlplus-macos.x64-12.2.0.1.0-2.zip
```

### 設定
```bash
# -- インストールディレクトリを決める（任意の場所）
$ /Users/ex-hibition/Development/oracle

# -- バイナリファイルを解凍、作成されたディレクトリに解凍したファイルをマージする
$ unzip instantclient-basic-macos.x64-12.2.0.1.0-2.zip
$ unzip instantclient-sqlplus-macos.x64-12.2.0.1.0-2.zip

# -- 環境変数設定
$ cat ~/.bash_profile 
export DYLD_LIBRARY_PATH=~/Development/oracle/instantclient_12_2
export NLS_LANG=Japanese_Japan.JA16SJIS

export PATH=$PATH:$DYLD_LIBRARY_PATH

# -- .bash_profile再読み込み
$ source ~/.bash_profile

# -- PyCharmなどアプリケーションからOracleClientを利用する場合は以下のシンボリックリンクを作成する
ln -s /Users/ex-hibition/Development/oracle/instantclient_12_2/libclntsh.dylib /usr/local/lib/libclntsh.dylib
```

## RDS接続確認
- https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/UserGuide/USER_ConnectToOracleInstance.html

```sql
$ sqlplus 'user_name@(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=rds_endpoint)(PORT=port))(CONNECT_DATA=(SID=database_name)))'

SQL*Plus: Release 12.2.0.1.0 Production on ?? 2?? 6 01:05:09 2019

Copyright (c) 1982, 2017, Oracle.  All rights reserved.

?p?X???[?h????͂??Ă???????: 
?ŏI???탍?O?C??????: ?? 2??  06 2019 00:44:28 +09:00


Oracle Database 12c Standard Edition Release 12.1.0.2.0 - 64bit Production
?ɐڑ?????܂????B
SQL> select sysdate from dual;

SYSDATE
--------
19-02-05

SQL> 
```