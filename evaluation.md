# プログラム自動評価機能
ファイルアップロードにより提出されたプログラムを自動評価する．Procsでは，Python3, CおよびC++に対応している．
実装には，RailsのActiveJobを利用し，非同期で実行される．
なお，実行には[Docker](https://www.docker.com/)を利用した[サンドボックス環境](sandbox)にて実行する．

## 設定
自動評価における制限値等は`Procs/config/initializers/constants.rb`内で定義している．
* LANGUAGES: 利用可能な言語
* EXT: 言語に対応したファイル拡張子
* RESULT: 評価結果の種類
* UPLOADS_PATH: テストデータや解答ファイル等のアップロードされたファイルの保存場所(`Procs/uploads`)
* UPLOADS_ANSWERS_PATH: 解答ファイルの保存場所(`Procs/uploads/answers`)
* UPLOADS_QUESTIONS_PATH: テストデータの保存場所(`Procs/uploads/questions`)
* EVALUATE_WORK_DIR: 自動評価時の一時作業ディレクトリ(`Procs/tmp/answers`)
* DOCKER_PATH: サンドボックス環境のDockerfileの保存場所(`Procs/docker`)
* TIMEOUT_LIMIT: 自動評価時のWall-Clock時間の制限
* FILESIZE_LIMIT: 自動評価時に作成可能なファイルサイズ
* UID_MIN, MAX: 自動評価時に利用するUID
   * デフォルトでは20000-40000
   * 競合する場合は変更するべき


## 実行キュー
自動評価・剽窃チェックに利用しているキューの設定により同時実行の数等を設定できる．
`Procs/config/sidekiq.yml`

* concurrency: 同時実行できる最大値
   * 上記のメモリ制限等と
* logfile: 実行時のログ
* queues: キューの優先度
   * デフォルトでは 自動実行:剽窃チェック = 7:3
キューが起動していない場合は自動評価が行われないため注意
* 起動コマンド`bundle exec sidekiq -C ./config/sidekiq.yml -e production -d`

またキューの状態は`http://yourdomain.com/sidekiq`で確認できる
失敗が多い場合は設定ミスやバグがある場合がある


また，`Procs/app/jobs/evaluate_*.rb`が各自動評価の実体．
実行時の引数で上記で指定していないオプションもあるが，変更すると実行できない場合があるため変更する際は注意
オプションについては[Dockerのドキュメント](https://docs.docker.com/engine/reference/commandline/run/)を参照
