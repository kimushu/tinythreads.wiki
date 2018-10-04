TinyThreadsはIntel(Altera) NiosII CPUに対応しています。NiosII SBT (Software Build Tools)に統合することで、新規プロジェクト作成時にBSPの一種として選択できるようになります。

# 導入方法

+ フォルダの置き場を決めて下さい。特定のプロジェクト用フォルダの中ではなく、あなたのホームディレクトリの下など共通の場所を選択することを推奨します。
+ [リリース一覧](https://github.com/kimushu/tinythreads/releases)から必要なバージョンのzipやtarballを取得し、上記のフォルダに展開して下さい。
  * IP置き場にgitリポジトリをクローンしても構いません。
  * `tinythreads`フォルダの中身だけではなく、フォルダ階層ごと展開してください。
+ Quartusを起動し、「Tools」→「Options...」からオプション設定画面を開き、「IP Catalog Search Locations」を選択します。
+ Global IP search directoryに、上記のフォルダを登録してください。
  * その際、再帰的にIPが検索されるよう、「**/*」をフォルダ名の末尾に追加してください。
  * 例: ![](wiki/images/ipcat.png)
