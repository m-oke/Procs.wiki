# Webサーバの設定
Procsでは，Webアプリケーションサーバにunicorn，Webサーバにnginxで自動構築する．
変更する場合は下記を参考に．

## unicornの設定
`Procs/config/unicorn.rb`に設定ファイル
* SOCKER: ソケットファイルの場所
* PID: pidファイルの場所
* OUTLOG, ERRLOG: 各ログファイルの場所


## nginx
`/etc/nginx/unicorn.conf`
* listen: 受け付けるipやポート．
* server_name: ドメイン名．
* access_log, error_log: ログファイルの場所
* root:Procsのルートディレクトリ．デフォルトでは`Procs/public`．インストール場所が異なる場合は変更しないとエラー

## 起動と停止
Procsはunicornとnginxの両方が起動していなければならない
### スクリプト
* `Procs/start.sh`および`Procs/stop.sh`は起動・停止スクリプト
  * nginxは自動起動が前提であるが，起動していない場合は`sudo service nginx start`
  * uniconの自動起動の設定はされていないため，サーバ再起動時等に実行するように
