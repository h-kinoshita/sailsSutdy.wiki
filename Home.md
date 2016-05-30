Welcome to the sailsSutdy wiki!

## mySQLの接続部分でハマった。
以下のコマンドを行い、mySQLをインストールした。
```
npm install -s sails-mysql
```

その後mySQLサーバーをローカル起動した時、以下のエラーが発生した。
```
mysql.server start```
ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/tmp/mysql.sock' (2)
```

ログを確認するために、以下のコマンドを実行
```
 mysqld_safe
```

すると何件かpermissionエラーが発生していることが判明。
以下のコマンドを実行し、権限を変更した。
```
sudo chown -R [username] /usr/local/var/mysql
```

再度、mySQLサーバーをローカル起動すると正常に起動した。
```
mysql.server start
Starting MySQL
... SUCCESS!
```

あぶねー
