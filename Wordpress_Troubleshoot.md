この章では、よくある質問に対する解答を記載しています。

## ■ http://localhost にアクセスできない

作業ディレクトリに移動し、`docker-compose ps -a`で得られる結果について、下記の2点を確認してください。
- `wordpress_db`, `wordpress_web`のそれぞれの`State`が`Up`となっている
- `wordpress_web`の`Ports`が`0.0.0.0:80->80/tcp`となっている
```
$ cd my-first-docker-wordpress-master
$ docker-compose ps -a
    Name                   Command               State          Ports        
-----------------------------------------------------------------------------
wordpress_db    docker-entrypoint.sh mysqld      Up      3306/tcp, 33060/tcp 
wordpress_web   docker-entrypoint.sh apach ...   Up      0.0.0.0:80->80/tcp  
wp_phpmyadmin   /docker-entrypoint.sh apac ...   Up      0.0.0.0:9000->80/tcp
```


## ■ `State`列に`Up`となっていないものがある

ターミナルから作業ディレクトリに移動し、`docker-compose restart`を実行してください。

```
$ docker-compose restart
Restarting wordpress_web ... done
Restarting wp_phpmyadmin ... done
Restarting wordpress_db  ... done
```

`docker-compose ps -a`を実行し、`State`が`Up`となっているか確認してください。
それでもまだ`Up`となっていない場合は、作成した開発環境をすべて削除し、[[WordPressのインストール|Wordpress_Setup]]からやり直してください。


## ■ `Ports`の表示がおかしい

ターミナルから作業ディレクトリに移動し、`docker-compose stop`を実行してください。
zipファイルをダウンロードしなおして、`wordpress`ディレクトリ以外のファイルをすべて入れ替えてください。
入れ替えが完了したら、`docker-compose up -d`を実行してください。


## ■ 作成した開発環境をすべて削除したい

ターミナルから作業ディレクトリに移動し、`docker-compose down`を実行した後、`docker volume prune`コマンド実行してください。
なお、この操作は元には戻せない操作ですので、十分に確認してから行ってください。

```
$ docker-compose down
Removing wordpress_web ... done
Removing wp_phpmyadmin ... done
Removing wordpress_db  ... done
Removing network my-first-docker-wordpress-master_default

$ docker volume prune
WARNING! This will remove all local volumes not used by at least one container.
Are you sure you want to continue? [y/N] y
Deleted Volumes:
my-first-docker-wordpress-master_wpdb_data

Total reclaimed space: 208.8MB 
```

作業ディレクトリの`wordpress`フォルダについても、開発で作成したテーマやプラグインがもう不要であることを確認の上、削除してください。
```
$ rm -rf wordpress
```
