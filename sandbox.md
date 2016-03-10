# サンドボックス環境について
サンドボックス環境の構築は[Docker](https://www.docker.com/)を利用し構築している．

## Dockerfile
利用するコンテナイメージは[こちら](https://github.com/m-oke/Procs_sandbox)
* python3用イメージとcpp,c兼用のイメージがある
* groups関数, time関数およびpython3のみ実行可能
* 実行用ユーザexec_userと実行用グループexec_groupを作成している
   * 競合する場合は注意
* bashの組み込み関数の制限(cd等)

## 構築
* `Procs/docker/scripts/init.sh`を実行することでそれぞれビルドする
   * それぞれ`procs/python_sandbox`, `procs/cpp_sandbox`になる
