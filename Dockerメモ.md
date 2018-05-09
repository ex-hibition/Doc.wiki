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
    - /opt/oracle/oradata をホストに事前作成しておく
    - メモリサイズを1g指定

```bash
sudo docker run --shm-size="1g" --name orcl -p 1521:1521 -p 5500:5500 -v /mnt/oradata:/opt/oracle/oradata -e ORACLE_SID=orcl -e ORACLE_PDB=pdb1 oracle/database:11.2.0.2-xe
```

- sys のパスワードを確認する

```bash
sysdbaのパスワードを確認する
ORACLE PASSWORD FOR SYS AND SYSTEM: 85cf6f29b23c9244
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
