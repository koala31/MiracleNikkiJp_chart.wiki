## **行末コードはCR+LFでコミットします** csv xml vbsが対象です  
GitHubのwebによるuploadも使われることを前提とします。
GitHubのwebによるuploadでは行末コードの変換がないので(実験による結果です)
リポジトリの中身自体をCR+LFに統一することにしました。  
gitツールの設定をお願いします。
設定方法は、gitツールによると思いますが、
例えばリポジトリのconfigファイルの[core]に、autocrlf = false を記述するなどの方法が使えると思います。

## 使用する文字コードと改行コードのまとめ
* csv ファイル utf-8(BOM付き) CR+LF
* xml ファイル utf-8(BOM付き) CR+LF
* vbs ファイル shift_jis(BOMなし) CR+LF
* md ファイル utf-8(BOMなし) LF
