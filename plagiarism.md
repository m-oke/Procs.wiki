# 剽窃チェック機能

## ローカル剽窃チェック
学生が提出した解答ファイル同士の類似度を計算する．
類似度の計算には，[The software and text similarity tester SIM](http://dickgrune.com/Programs/similarity_tester/)と[Clone Digger](http://clonedigger.sourceforge.net/)を利用．

それぞれの類似するトークン(単語や`()`等の記号といった文章の区切り)を検出し，全トークン数から類似度を計算して表示する．

## Web剽窃チェック
学生が提出した解答ファイルと問題作成時のWeb剽窃チェックキーワードをもとに[Bing](https://www.bing.com/)を利用して検索し，関連するWebページを検出する．
なお，利用するには[Bing Search API](http://datamarket.azure.com/dataset/bing/search)でAPI keyを取得する必要がある．
無料の範囲では 5000 query/month(2016/3/10)であるため注意．
API keyは `Procs/.env`内の`BING_APIKEY=apikey`のように記載すること．
記載後はProcsを再起動する必要がある．
