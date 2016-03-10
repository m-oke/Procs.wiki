# 各コントローラについて

コントローラ名|概要
--------------|----
users/registrations|ユーザ新規作成
users/sessions|ログイン
lessons| 授業
questions| 問題
answer | 解答
user_lessons| ユーザと授業の関連
help | ヘルプページ


## users
ユーザ管理には[devise](https://github.com/plataformatec/devise)を利用している．
ページとコントローラを実装すればパスワード管理等も実装可能．

## lessons
授業作成・編集などを行う．


## questions
問題作成・編集などを行う．
問題作成時にはファイルの保存等を行っている．
また，パブリック問題はquestion_id=1としてハードコーディングされているため注意．

## answer
解答の作成等を行う．
自動評価や剽窃チェックは`Procs/jobs/`にあるジョブ用のスクリプトを呼びだす．

## user_lessons
ユーザの授業への参加を行う．

## help
ヘルプページ用のダミーコントローラ．
