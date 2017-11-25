## 概要
- RubyでOracleDBに接続する方法をググるとそれなりにヒットするが、地味にハマったので手順を残す
- 基本的に以下手順に沿って設定する
	- https://github.com/kubo/ruby-oci8/blob/master/docs/install-instant-client.md

## 前提条件
- Vagrant 上に CentOS6.7 の guestOS を準備
- Ruby は rbenv で導入済み
- bundler は gem で導入済み
- Oracle11gXE を導入済み

## 事前準備
- OracleDBにテストテーブル/データを作成する
```sql
-- DB接続
SQL> conn system

-- create user
SQL> create user vagrant identified by vagrant;

-- 権限設定
SQL> grant connect, resource to vagrant;
SQL> quit

-- 接続確認
$ sqlplus vagrant/vagrant@xe

-- create table
create table product (
code varchar2(10),
name varchar2(100)
);

-- data insert
insert into product values ('p00001', 'test product p1');
insert into product values ('p00002', 'test product p2');
```

## 手順

### Oracle Instant Client 導入
- OTNからrpmパッケージをDL
	- http://www.oracle.com/technetwork/database/features/instant-client/index-097480.html
```
$ mkdir /opt/oracle/
$ rpm -ivh path/to/oracle-instantclient-basic-12.1.0.2.0-1.x86_64.rpm
$ rpm -ivh path/to/oracle-instantclient-devel-12.1.0.2.0-1.x86_64.rpm
$ rpm -ivh path/to/oracle-instantclient-sqlplus-12.1.0.2.0-1.x86_64.rpm
```

- パスを設定
```
$ LD_LIBRARY_PATH=/usr/lib/oracle/12.1/client/lib
$ export LD_LIBRARY_PATH

# -- ORACLE_HOMEが未設定の環境では LD_LIBRARY_PATH と同じパスを設定する
$ ORACLE_HOME=/usr/lib/oracle/12.1/client/lib
$ export ORACLE_HOME
```

### OCI8 導入
- bundler 経由
```
$ echo "gem 'ruby-oci8'" >> Gemfile
$ bundle install --path vendor/bundle
$ bundle list | grep oci8
```

### 接続確認
- irb 経由
```ruby
$ irb
> require 'bundler'
> Bundler.require
> conn=OCI8.new('vagrant','vagrant','localhost/xe')
> conn.exec('select sysdate from dual') do |r| p r.join(',') end
> conn.exec('select * from product') do |r| p r.join(',') end
> exit
```