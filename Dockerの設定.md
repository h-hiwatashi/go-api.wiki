# mysql
* image: mysql:8.3: MySQLのバージョン8.3を使用します。
* container_name: go_clean_arch_mysql: コンテナ名
* command: mysqld --user=root: コンテナ起動時にmysqldをrootユーザーとして実行します。
* ports: ホストの3306ポートをコンテナの3306ポートにマッピングします。
* environment: 環境変数を設定します。
* MYSQL_DATABASE: データベース名をgo_clean_archに設定します。
* MYSQL_USER: データベースユーザーをuserに設定します。
* MYSQL_PASSWORD: データベースユーザーのパスワードをpasswordに設定します。
* MYSQL_ROOT_PASSWORD: rootユーザーのパスワードをrootに設定します。
* TZ: タイムゾーンをAsia/Tokyoに設定します。
* volumes: ホストのファイルシステムをコンテナ内にマウントします。
* ./mysql.sql:/docker-entrypoint-initdb.d/init.sql: ホストのmysql.sqlファイルをコンテナ内の/docker-entrypoint-initdb.d/init.sqlにマウントし、初期化スクリプトとして実行します。
* healthcheck: コンテナのヘルスチェックを設定します。
* test: mysqladmin ping -h localhostコマンドを実行してMySQLサーバーが稼働しているかを確認します。
* timeout: コマンドがタイムアウトするまでの時間を5秒に設定します。
* retries: ヘルスチェックを最大10回再試行します。
* この設定により、MySQLコンテナは指定された設定に従って起動し、データベースの初期化とヘルスチェックが行われます。