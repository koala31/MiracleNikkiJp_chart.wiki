以下、Excel 2013での情報です。

* **別シートへの参照上限数**  
XMLスプレッドシートから別のシートを参照して計算するわけですが、この参照の数に上限がありました。  
65550個以上はNGとのことなので、65549が上限でしょうか。  
![別シート参照の上限](images/ExcelXmlRefLimit.png)

* **条件付き書式**
自動的にセル色や文字色を変える手段としてExcelの条件付き書式を使いますが、
これがXMLになったときに数上の制限がありました。  
例えば次のような部分で、`<Condition>`から`</Condition>`の数は、ひとつの`<ConditionalFormatting`の中に最大3のようです。  
つまり、ひとつの部分領域に対して条件は3つまでということのようです。

`	<ConditionalFormatting xmlns="urn:schemas-microsoft-com:office:excel">`  
`		<Range>R13C11:R32C20</Range>`  
`		<Condition>`  
`			<Value1>(ISERROR(FIND(RC,&quot;S&quot;))=FALSE)</Value1>`  
`			<Format Style='color:#FFB414;font-weight:700'/>`  
`		</Condition>`  
`	</ConditionalFormatting>`  

また、XMLスプレッドシートをExcelで開いて条件付き書式を編集しようとすると、
ダイアログボックスの表示上、ルールの数式が全て先頭の定義の数式になったように見えました。
実際の動作は適切ですし、いったんExcelブック(*.xlsx)で保存してそれを開く
ダイアログボックスの内容も正しい数式に戻りました。  