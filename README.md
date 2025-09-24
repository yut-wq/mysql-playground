# MySQL Playground

このプロジェクトは、Docker Compose を使用して MySQL 8.0 データベース環境を簡単に構築・管理するためのものです。

データベースの勉強のために使用します。

## 構成ファイル

- `compose.yaml`: MySQL サーバーの Docker コンテナ設定ファイル。
- `db_data/`: MySQL のデータ永続化用ディレクトリ（コンテナの `/var/lib/mysql` にマウント）。

## 使い方

### 1. コンテナの起動

```sh
docker compose up -d
```

### 2. MySQL への接続

- ホスト: `localhost`
- ポート: `3306`
- ユーザー: `docker`
- パスワード: `docker`
- データベース: `test`

例：

```sh
mysql -h 127.0.0.1 -P 3306 -u docker -p
docker
```

### 3. コンテナの停止

```sh
docker compose down
```

## 環境変数（compose.yaml より）

- `MYSQL_ROOT_PASSWORD`: root ユーザーのパスワード（デフォルト: root）
- `MYSQL_DATABASE`: 作成されるデータベース名（デフォルト: test）
- `MYSQL_USER`: 作成される一般ユーザー名（デフォルト: docker）
- `MYSQL_PASSWORD`: 一般ユーザーのパスワード（デフォルト: docker）

## 注意事項

- `db_data/` ディレクトリは MySQL のデータ永続化に使用されます。消去するとデータベース内容も消えます。
- 証明書ファイル等も `db_data/` に格納されます。

## 参考

- [MySQL Docker Hub](https://hub.docker.com/_/mysql)
- [Docker Compose 公式ドキュメント](https://docs.docker.com/compose/)
