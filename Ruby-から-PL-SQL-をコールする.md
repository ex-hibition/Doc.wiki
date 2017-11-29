## 概要
- 以下参照
- https://github.com/rsim/ruby-plsql

## 環境
- Vagrant 上に CentOS6.7 の guestOS を準備
- Ruby は rbenv で導入済み
- bundler は gem で導入済み
- Oracle11gXE を導入済み
- ruby-oci8 を導入済み
- Oracle 周りの環境変数設定済み

## 前準備
- OracleDBにストアドプロシージャ／ファンクションを作成する
```sql
-- create function
CREATE OR REPLACE FUNCTION test_func
(
	param IN number
)
RETURN number
IS
BEGIN
	RETURN param * 5 ;
END;
/

-- 確認
SQL> select test_func(10) from dual;

TEST_FUNC(10)
-------------
	   50

SQL>

-- create procedure
CREATE OR REPLACE PROCEDURE test_proc
(
	result OUT varchar2
)
IS
	cursor cur is select sysdate from dual;
BEGIN
	for rec in cur LOOP
		DBMS_OUTPUT.PUT_LINE('now date : ' || rec.sysdate);
		result := 'now date : ' || rec.sysdate;
	END LOOP;
END;
/
-- 確認
SQL> var aa varchar2(50)
SQL> call test_proc(:aa);
now date : 2017/11/29 15:16:52

コールが完了しました。

SQL> print aa

AA
--------------------------------------------------------------------------------
now date : 2017/11/29 15:16:52

SQL> 
```

## 手順

### ruby-plsql 導入
```
$ echo "gem 'ruby-plsql'" >> Gemfile
$ bundler install --path vendor/bundle
```

### サンプルコード
```ruby
# plsql_exec.rb 
require 'bundler'
Bundler.require

plsql.connection = OCI8.new('vagrant','vagrant','//localhost/xe')

p plsql.test_func(10)
p plsql.test_proc()
```

### 接続確認
- irb 経由
```ruby
$ irb
> require 'bundler'
> Bundler.require
> plsql.connection = OCI8.new('vagrant','vagrant','localhost/xe')
* plsql.test_proc()
=> {:result=>"now date : 2017/11/29 15:42:43"}
* plsql.test_func(10)
=> 50
* exit
```