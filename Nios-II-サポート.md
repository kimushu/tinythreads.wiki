TinyThreadsはIntel(Altera) Nios II CPUに対応しています。Nios II Software Build Toolsに統合することで、新規プロジェクト作成時にBSPの一種として選択できるようになります。

# インストール方法

+ フォルダの置き場を決めて下さい。特定のプロジェクト用フォルダの中ではなく、あなたのホームディレクトリの下など共通の場所を選択することを推奨します。
+ [リリース一覧](https://github.com/kimushu/tinythreads/releases)から必要なバージョンのzipやtarballを取得し、上記のフォルダに展開して下さい。
  * zipやtarballの代わりに、IP置き場にgitリポジトリを直接クローンしても構いません。
    * その場合は使用するバージョンのタグをチェックアウトしてください。masterブランチは開発途中の状態が含まれる場合があるため推奨しません。
  * `tinythreads`フォルダの中身だけではなく、フォルダ階層ごと展開してください。
+ Quartusを起動し、「Tools」→「Options...」からオプション設定画面を開き、「IP Catalog Search Locations」を選択します。
+ Global IP search directoryに、上記のフォルダを登録してください。
  * その際、再帰的にIPが検索されるよう、「**/*」をフォルダ名の末尾に追加してください。
  * 例: ![](images/ipcat.png)
+ OKを押してオプション設定画面を閉じ、変更を保存してください。
+ NiosII SBTのEclipseを起動し、「File」→「New」→「Nios II Board Support Package」を選択してください。
  + 次の例のように、BSP typeにTinyThreadsが追加されていれば導入完了です。
    ![](images/bsptype.png)

# 新規プロジェクトへの適用方法

+ BSPプロジェクトの作成時に、BSP typeから「TinyThreads」を選んで下さい。
+ BSPプロジェクト作成後、必要に応じて、BSP EditorのMainタブにある「tinyth」グループの設定を変更してください。設定項目はCommonとAdvancedの両方にあります。
  ![](images/bspeditor.png)

# 既存プロジェクトへの適用方法

残念ながらNios II開発環境では既に作成したBSPプロジェクトのOSを変更に対応していません。
BSPプロジェクトの作り直しが必要です。

+ 必要に応じて、古いBSPプロジェクトの名前を変更してください。
+ 新規BSPプロジェクトをBSP typeとしてTinyThreadsを選択して作成してください。
+ 古いBSPプロジェクトから、追加のファイルや設定を移行してください。
+ 各アプリケーションプロジェクトのProperies→Nios II Application Propertiesを開き、BSP project locationを新規BSPプロジェクトの場所に変更してください。
