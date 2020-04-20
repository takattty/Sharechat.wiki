# MySQLのコマンド集

### データベースの作成
``CREATE DATABASE <データベース名>;``

### データベースの表示
``show databases;``

### データベースの指定
``use データベース名;``

### テーブルの表示
``show tables;``

### パスワード変更
``mysql > USE mysql;``

``mysql > ALTER USER 'root'@'localhost' identified BY 'hoge';``