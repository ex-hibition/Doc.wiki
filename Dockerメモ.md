## 概要
- ROUTEのwebapiをDockerで動かしたかったので触ってみた
- 開発環境にoracle dbのDokcerコンテナ動かしたらwebapiのテストしやすいと思った

# Docker初回起動できないとき

## bridge作成
```
$ sudo ip link add name docker0 type bridge
```

## ipアドレス割り当て
```
$ sudo ip addr add dev docker0 192.168.42.1/24
```

# oracle公式手順でDockerイメージを構築する

## 参考ページ
- http://chiroito.hatenablog.jp/entry/2016/12/28/235627
- http://ryoichi0102.hatenablog.com/entry/2017/12/14/183046

## 手順
- バイナリファイルをDL
    - ユーザ登録が必要
    - http://www.oracle.com/technetwork/jp/database/database-technologies/express-edition/downloads/index.html
    - oracle-xe-11.2.0-1.0.x86_64.rpm.zip

- スクリプト群をgit clone
    - https://github.com/oracle/docker-images.git

- git clone で作成された以下ディレクトリにバイナリファイルをzipのまま配置

```
docker-images/OracleDatabase/SingleInstance/dockerfiles/11.2.0.2/
```

- 環境作成

```bash
docker-images/OracleDatabase/SingleInstance/dockerfiles/buildDockerImage.sh を実行する

$ ./buildDockerImage.sh -v 11.2.0.2 -x
```

- docker image確認

```bash
$ sudo docker images
REPOSITORY            TAG                 IMAGE ID            CREATED             SIZE
oracle/database       11.2.0.2-xe         84820cda6ace        47 seconds ago      1.13GB
:
$ pwd
```

- データベース作成
    - メモリサイズを1g指定
    - sysユーザのパスワードを指定

```bash
docker run --shm-size="1g" --name orcl -p 1521:1521 -e ORACLE_PWD=oracle -e ORACLE_SID=orcl oracle/database:11.2.0.2-xe
```

- コンテナに入ってsqlplusにログインしてみる(1)

```sql
$ sudo docker exec -it orcl /bin/bash
bash-4.2# sqlplus sys/xxxxx@localhost:1521/XE as sysdba

SQL*Plus: Release 11.2.0.2.0 Production on Wed May 9 07:32:33 2018

Copyright (c) 1982, 2011, Oracle.  All rights reserved.


Connected to:
Oracle Database 11g Express Edition Release 11.2.0.2.0 - 64bit Production

SQL> select sysdate from dual;

SYSDATE
---------
09-MAY-18

SQL>

```

- コンテナに入ってsqlplusにログインしてみる(2)

```sql
(dev_3.6.4) [sci00957@kitaura001 ~]$ sudo docker exec -it orcl sqlplus sys/xxxxx@XE as sysdba

SQL*Plus: Release 11.2.0.2.0 Production on Wed May 9 07:34:48 2018

Copyright (c) 1982, 2011, Oracle.  All rights reserved.


Connected to:
Oracle Database 11g Express Edition Release 11.2.0.2.0 - 64bit Production

SQL> select sysdate from dual;

SYSDATE
---------
09-MAY-18

SQL>
```

## DBユーザ作成
```sql
-- ユーザ作成
CREATE USER TEST001 IDENTIFIED BY TEST001 DEFAULT TABLESPACE USERS TEMPORARY TABLESPACE TEMP;
-- DBA権限付与
GRANT DBA TO TEST001;
-- 表領域使用制限なし
GRANT UNLIMITED TABLESPACE TO TEST001;
```

## テーブル作成
```sql
-- テーブル作成
CREATE TABLE USERS
(
   USER_ID           VARCHAR2(8) NOT NULL,
   DEPT_NO           VARCHAR2(8),
   USER_NAME         VARCHAR2(32),
   CREATED_ON        DATE DEFAULT SYSDATE,
   MODIFIED_ON       DATE
);

-- データ投入
INSERT INTO USERS VALUES ('USER0001', 'D001', 'TEST-USER-1', SYSDATE, SYSDATE);
INSERT INTO USERS VALUES ('USER0002', 'D002', 'TEST-USER-2', SYSDATE, SYSDATE);
INSERT INTO USERS VALUES ('USER0003', 'D002', 'TEST-USER-3', SYSDATE, SYSDATE);
COMMIT;
```

# OracleDBを参照するDockerイメージを構築する

## Dockerfile
- Oracle ClientはOTNからDLしておく

```bash
# 公式centos7イメージを利用 
FROM centos:7

## python設定
# IUSリポジトリ利用
RUN yum install -y https://centos7.iuscommunity.org/ius-release.rpm

# python36インストール
RUN yum install -y python36u python36u-devel python36u-libs python36u-pip

## oracle client設定
# oracleクライアント用ディレクトリを作成してコンテナにコピー
RUN mkdir -p /opt/oracle/
ADD oracle/instantclient-basic-linux.x64-12.2.0.1.0.zip /opt/oracle/
ADD oracle/instantclient-sdk-linux.x64-12.2.0.1.0.zip /opt/oracle/

# unzip,libaioインストール
RUN yum install -y unzip libaio

RUN unzip /opt/oracle/instantclient-basic-linux.x64-12.2.0.1.0.zip -d /opt/oracle/
RUN unzip /opt/oracle/instantclient-sdk-linux.x64-12.2.0.1.0.zip -d /opt/oracle/

RUN ln -s /opt/oracle/instantclient_12_2 /opt/oracle/instantclient
RUN ln -s /opt/oracle/instantclient/libclntsh.so.12.1 /opt/oracle/libclntsh.so

ENV LD_LIBRARY_PATH=/opt/oracle/instantclient \
    ORACLE_HOME=/opt/oracle/instantclient

# アプリケーションディレクトリ作成
RUN mkdir -p /usr/local/app/routeapi/
ADD routeapi.py /usr/local/app/routeapi/
ADD requirements.txt /usr/local/app/routeapi/

# cx_Oracle, flaskインストール
RUN pip3.6 install --upgrade pip
RUN pip3.6 install -r /usr/local/app/routeapi/requirements.txt

# flask実行
ENTRYPOINT ["python3.6","/usr/local/app/routeapi/routeapi.py"]
```

## 確認

### DockerコンテナのIPアドレスを確認
```bash
(dev_3.6.4) [test001@host001 ~]$ docker network inspect bridge
[
    {
        :
        "Containers": {
            "4811781d813ff8468f0a8d96e06d4a4c8404e255b70f942d884e492c819d6834": {
                "Name": "client",
                "EndpointID": "186cbfe8121f9b270cd6c8c0a39943b503f2629756a3000bca30408820cbee23",
                "MacAddress": "02:42:c0:a8:2a:03",
                "IPv4Address": "192.168.42.3/24",
                "IPv6Address": ""
            },
            "d0a46e273e15f25ca827a40776303d75f641158bc20ae06daf795eb801a5bc5f": {
                "Name": "orcl",
                "EndpointID": "9f60449860dd7e6cd4d3c0a8077f59e7e7e04961dd78ad51a021ff7d1fb289f5",
                "MacAddress": "02:42:c0:a8:2a:02",
                "IPv4Address": "192.168.42.2/24",
                "IPv6Address": ""
            }
        },
        :
    }
]
(dev_3.6.4) [test001@host001 ~]$
```

### 接続
```sql
(dev_3.6.4) [test001@host001 docker_routeapi]$ docker run -it --name=client 8ad4b51e2c3e /bin/bash
[root@4811781d813f /]# python3.6
Python 3.6.5 (default, Apr 10 2018, 17:08:37)
[GCC 4.8.5 20150623 (Red Hat 4.8.5-16)] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import cx_Oracle
>>> conn = cx_Oracle.connect("test001","test001","192.168.42.2:1521/XE")
>>> cursor = conn.cursor()
>>> cursor.execute("select * from users")
<cx_Oracle.Cursor on <cx_Oracle.Connection to test001@192.168.42.2:1521/XE>>
>>> for rec in cursor:
...     print(rec)
...
('USER0001', 'D001', 'TEST-USER-1', datetime.datetime(2018, 5, 10, 4, 58, 37), datetime.datetime(2018, 5, 10, 4, 58, 37))
('USER0002', 'D002', 'TEST-USER-2', datetime.datetime(2018, 5, 10, 4, 58, 37), datetime.datetime(2018, 5, 10, 4, 58, 37))
('USER0003', 'D002', 'TEST-USER-3', datetime.datetime(2018, 5, 10, 4, 58, 39), datetime.datetime(2018, 5, 10, 4, 58, 39))
>>>
```

## flaskテスト
- requirements.txt

```bash
cx_Oracle
flask
```

- testapi.py

```python
from flask import Flask, jsonify
import cx_Oracle

app = Flask(__name__)

conn = cx_Oracle.connect("test001","test001","192.168.42.2:1521/XE")
cursor = conn.cursor()

cursor.execute("select * from users")
list = []

for user_id, dept_no, user_name, created_on, modified_on in cursor:
    dict = {"user_id": user_id,
            "dept_no": dept_no,
            "created_on": created_on,
            "modified_on": modified_on
           }
    list.append(dict)


@app.route('/')
def index():
    return "Hello World!"

@app.route('/routeapi/users', methods=['GET', 'POST'])
def users():
    return jsonify({'body': list})

if __name__ == '__main__':
    app.run(debug = True)
```
