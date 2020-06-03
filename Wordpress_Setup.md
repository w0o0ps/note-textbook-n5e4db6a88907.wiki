この章では、LAMPとWordPress環境を構築していきます。

## ■ zipファイルの解凍

ダウンロードした`my-first-docker-wordpress-master.zip`ファイルを解凍してください。
解凍すると、下記のようなファイルが作成されます。
```
my-first-docker-wordpress-master/.env  
my-first-docker-wordpress-master/.gitignore  
my-first-docker-wordpress-master/README.md  
my-first-docker-wordpress-master/docker-compose.yml  
my-first-docker-wordpress-master/mysql/initdb.d/.gitkeep  
my-first-docker-wordpress-master/mysql/mycustom.cnf
```

解凍したフォルダの下がそのまま、開発の作業ディレクトリになります。
`my-first-docker-wordpress-master`というフォルダ名は、好きな名前に任意で変更しても動作に影響はありません。

解凍して作成された`my-first-docker-wordpress-master`フォルダは、[[Dockerのインストール|Docker_Install]]で設定した共有フォルダの配下に配置してください。
(共有フォルダの直下でなくてもかまいませんが、共有フォルダで設定したPATHで始まる場所に配置する必要があります。)

すでに共有フォルダ配下に配置済みの場合は、何もする必要はありません。


## ■ DockerコンテナでWordpressとLAMP環境をサクっと構築

ターミナルから解凍ディレクトリに移動し、`docker-compose up -d`を実行します。

```
$ cd my-first-docker-wordpress-master
$ docker-compose up -d
```

必要なDockerイメージがダウンロードされた後、下記のようなログが出ます。
```
Creating wordpress_db ... done
Creating wordpress_web ... done
Creating wp_phpmyadmin ... done
```

以上で、WordPressの実行に必要なLAMPコンテナの作成とWordPressのインストールは完了です。

続いて、[[WordPress初期設定|Wordpress_Init]]を行ってください。
