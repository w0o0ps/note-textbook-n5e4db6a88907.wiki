この章では、WordPress開発で必要となる情報や、Dockerコンテナ環境での操作についてまとめています。

## ■ WordPressテーマやプラグインの開発

docker-composeをつかったLAMPとWordPressの開発環境の構築が完了すると同時に、作業ディレクトリの中に、新たに`wordpress`というフォルダが自動で作成されます。

```
$ pwd
/Users/kwsk-pro/Workspace/my-first-docker-wordpress-master
$ ls -alh | grep wordpress
drwxr-xr-x@ 23 kwsk-pro  staff   736B Jun  3 22:10 wordpress
```

この`wordpress`の中に、テーマやプラグイン含むすべてのWordPressのコンテンツが入っています。
このディレクトリの階層を掘っていき、テーマやプラグインを追加すれば開発を開始できます。

がんばってください！


## ■ Wordpress管理画面へのログインURL

WordPressの初期設定が完了すると、http://localhost はブログのトップ画面が表示されるようになります。

WordPressの管理画面にログインするには、http://localhost/wp-login.php にアクセスしてください。


## ■ phpmyadminの活用

テーマの開発ではほぼ利用しませんが、データベースにデータを保存するようなプラグインを開発するときや、ちょっとデータベースの中身を見てみたいな、という時に便利なツールとして、`phpmyadmin`もレシピの中に入れておきました。

http://localhost:9000 でアクセスできます。
![docker-wordpress-8](https://github.com/w0o0ps/note-textbook-n5e4db6a88907/wiki/images/docker-wordpress-8.png)


## ■ Dockerコンテナの一時停止と再開

WordPressでの開発を一時停止する場合や、他の開発環境をDockerで起動する場合には、WordPress用のDockerコンテナは停止することをおすすめします。
ターミナルから作業ディレクトリに移動し、`docker-compose stop`を実行することで停止することができます。

```
$ cd my-first-docker-wordpress-master
$ docker-compose stop
Stopping wordpress_web ... done
Stopping wp_phpmyadmin ... done
Stopping wordpress_db  ... done
```

再開する時は、ターミナルから作業ディレクトリに移動し、`docker-compose start`を実行します。
```
$ cd my-first-docker-wordpress-master
$ docker-compose start
Starting wordpress_db  ... done
Starting wordpress_web ... done
Starting php_myadmin   ... done
```
