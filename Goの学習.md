# SQLBoiler psql導入ログ

> 環境

go version go1.18.3 darwin/amd64

postgres (PostgreSQL) 14.4

sqlboiler v4.11.0

## インストール

brew install postgresでコマンドプロンプトに表示された通りにパスを通したり、不要なフォルダを削除する


### Postgresの操作

psql -lでデータベース一覧が見れる

psql postgresで初期作成されているデータベースに入れる

create database sample_db;で新しくデータベースの作成が行うことができる。

\qでコンソールに戻り、psql sample_dbで新しく作ったDBに入れる。そこでテーブルを作成するか、SQLファイルを実行する。

### postgres (SQL)を使用する際のコマンド

-h ホスト名 -U ユーザー名 -d データベース名 -f sqlファイル名

`psql -h localhost -U hibi -d sample_db -f sql/1.sql`

## sqlboilerの導入

goの作業用フォルダで実行：postgresの場合

`go get -u -t github.com/volatiletech/sqlboiler`

`go get [github.com/volatiletech/sqlboiler/drivers/sqlboiler-psql](http://github.com/volatiletech/sqlboiler/drivers/sqlboiler-psql)`



Goのパスがうまくいってないとコマンドが見つからないと出てくるので設定

~/.bash_profile

`export GOPATH=/Users/ユーザー名/go`

`export PATH=$GOPATH/bin:$PATH`

https://qiita.com/awakia/items/7bf03fd96a74502073b8


`cp $GOPATH/bin/sqlboiler $GOROOT/bin/`

`cp $GOPATH/bin/sqlboiler-psql $GOROOT/bin/`

https://qiita.com/y-kaanai/items/7a1d274a441003144106


## バージョン確認

`sqlboiler --version`


## モデル作成

`sqlboiler psql`

コマンド実行でmodelsフォルダとファイル群が作成される
