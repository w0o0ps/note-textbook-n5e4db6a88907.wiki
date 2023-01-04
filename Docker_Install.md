この章では、Dockerコンテナの実行に必要となる、Desktop用のDockerアプリとその設定を行います。

## ■ Dockerデスクトップアプリケーションのインストール

[docker公式サイト](https://www.docker.com/get-started)から、ご自身のOSにあったDockerデスクトップアプリケーションをダウンロードし、インストールしてください。

インストール方法は下記(英語サイトです)に記載されています。
- Mac OSの場合 -> [Install Docker Desktop on Mac](https://docs.docker.com/docker-for-mac/install/)
- Windows OSの場合 -> [Install Docker Desktop on Windows](https://docs.docker.com/docker-for-windows/install/)

ターミナルを起動し、`docker`コマンドが実行できることを確認してください。

```
$ docker --version
Docker version 19.03.8, build afacb8b
```

## ■ Docker Composeのインストール

Docker for MacやDocker for Windowsのようなデスクトップの場合、Docker Composeはその一部に含まれてすでにインストールされているはずです。
個別にComposeをインストールする必要はありません。

その他のOSを利用している場合は、[こちら](http://docs.docker.jp/compose/install.html)に記載されている内容を参照してください。

ターミナルを起動し、`docker-compose`コマンドが実行できることを確認してください。

```
$ docker-compose --version
docker-compose version 1.25.4, build unknown
```

## ■ Docker共有フォルダの設定

起動中のDockerデスクトップアプリケーションの設定画面から、Dockerコンテナとファイルやフォルダを共有する設定を確認してください。

開発環境やこれから開発するアプリのソースコードを配置する親ディレクトリへのPATHを追加して、'Apply & Restart'を実行してください。

例) MacOSで`kwsk-pro`ユーザーのホームディレクトリ配下のすべてを共有
![docker-sharedfolder-setting](https://github.com/w0o0ps/note-textbook-n5e4db6a88907/wiki/images/docker-sharedfolder-setting.png)
