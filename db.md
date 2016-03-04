# データベースの構成

## ER図
![procs_db](img/Procs_db.png)

テーブル名|概要
----------|------
users|ユーザ
lessons|授業
questions|問題
samples|入出力サンプル
test_data|評価用の解答データ
question_keyword|WEB剽窃チェック用のキーワード
answers|解答
user_lessons|ユーザの授業への参加状況
lesson_questions|問題と授業の関連
internet_check_results|WEB剽窃チェック結果
local_check_results|ローカル剽窃チェック


### バックアップ方法
`mysqldump --single-transaction -u db_user -p Procs_production > dump.sql`でmysql用のダンプファイルが生成される．

## 補足
### lesson_questionsについて
Procsでは，パブリック問題や自分の作成した問題を参照して，異なる授業で出題できるため，中間テーブルとしてlesson_questionsがある．
各授業の問題一覧等は，lesson_questionsのレコードを参照している．
answersテーブルで，question_idとlesson_idを利用しているが，lesson_question_idのみを利用しても可能と思われる．
改善の余地有り．

### test_data, answersについて
解答用のテストデータはファイルアップロード形式で作成するが，test_dataテーブルではファイル名のみを保存し，実ファイルは内部ディレクトリに保存されている．
DBの文字コード等の影響を避けるため，自動評価時にファイル形式で入力・比較するためにこの形式にした．
同様に，answersテーブルにおいても解答ファイル自体は内部ディレクトリに保存されている．
管理画面等，一部機能においてレコードの作成とファイルアップロードができない場合があるため，改善の余地有り．

### users
ユーザの権限はroles_maskを利用している．
「学生，教員，管理者，システム管理者」の権限を持つ場合，それぞれ「8,12,14,15」となる

### パブリック問題について
すべてのユーザが利用できるパブリック問題は，`lesson_id=1`の授業として定義されている．
これはインストールスクリプトにより自動的に作成されるが，DBを触る際には注意するように．
