## XML形式を使う理由
Microsoft Excelの表を保存する際にデフォルトでは .xlsx になると思うのですが、
このファイル形式は中に何が記録されているかを容易に確認できず、
シェアする際に不安があります。
Excelでは「名前をつけて保存」をすると、XMLスプレッドシート形式で保存することができます。
XMLはテキストエディタで内容を確認することができるので安心です。  
![XMLで保存](images/saveas_xml.png)  

## XMLスプレッドシート形式から削除したい情報
編集した人の名前や記録日時が記録される箇所がありますので、これを削除します。

* \<Author>
* \<LastAuthor>
* \<Created>
* \<LastSaved>
* ss:Author 属性(セルのコメントに付くようです)

## GitHubのために変形する
* タグを行分割しない  
gitは行単位の変更管理となっているので、タグが複数行にならないよう1行に連結します。
* Rowを行分割しない  
gitは行単位の変更管理となっているので、Rowが複数行にならないよう1行に連結します。
これにより、リベースやチェリーピックを行った際にXMLの論理破壊が起こることを防止します。

## 外部csv参照の問題に関する修正
ExcelでXML保存したファイルが別のcsvファイルの内容を参照していると、
その.xmlファイルを再び開いた際にその参照が切れてしまうようです。  
幸い、参照の記述を旧来の書式に書き換えることで対処できました。  
MiracleNikkiJp_items.csv!  
となっているところを次のように変更します。  
'[MiracleNikkiJp_items.csv]MiracleNikkiJp_items'!  
MiracleNikkiJp_balance.csv! も同様に変更します。  
この書き換えに伴い、\<SupBook> の情報は不要となりますので \<SupBook> も丸ごと削除します。

## 自動編集スクリプト
これらの編集を毎度手作業で実施すると、失敗することも考えられますので、
wscriptで記述したスクリプトを用意しました。
  
* MiracleNikkiJp_chart.xmlの整形.vbs [ファイル一覧はこちら](https://github.com/koala31/MiracleNikkiJp_chart)
