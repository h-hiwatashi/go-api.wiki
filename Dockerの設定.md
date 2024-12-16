# mysql

| 項目             | 説明 |
|------------------|------|
| image            | MySQLのバージョン8.3を使用します。 |
| container_name   | コンテナの名前を`go_clean_arch_mysql`に指定します。 |
| command          | コンテナ起動時に`mysqld`を`root`ユーザーとして実行します。 |
| ports            | ホストの3306ポートをコンテナの3306ポートにマッピングします。 |
| environment      | 環境変数を設定します。 |
| MYSQL_DATABASE   | データベース名を`go_clean_arch`に設定します。 |
| MYSQL_USER       | データベースユーザーを`user`に設定します。 |
| MYSQL_PASSWORD   | データベースユーザーのパスワードを`password`に設定します。 |
| MYSQL_ROOT_PASSWORD | rootユーザーのパスワードを`root`に設定します。 |
| TZ               | タイムゾーンを`Asia/Tokyo`に設定します。 |
| volumes          | ホストのファイルシステムをコンテナ内にマウントします。 |
| ./mysql.sql:/docker-entrypoint-initdb.d/init.sql | ホストの`mysql.sql`ファイルをコンテナ内の`/docker-entrypoint-initdb.d/init.sql`にマウントし、初期化スクリプトとして実行します。 |
| healthcheck      | コンテナのヘルスチェックを設定します。 |
| test             | `mysqladmin ping -h localhost`コマンドを実行してMySQLサーバーが稼働しているかを確認します。 |
| timeout          | コマンドがタイムアウトするまでの時間を5秒に設定します。 |
| retries          | ヘルスチェックを最大10回再試行します。 |