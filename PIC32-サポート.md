TinyThreadsはMIPS32(r2以上)を採用したPIC32シリーズCPUに対応しています。
MPLAB X IDEのMPLAB Harmony Configuratorに統合させ、サードパーティーのライブラリとして選択できるようになります。

# インストール方法

+ Harmonyのインストール先にある、`third_party`フォルダを開いて下さい。
  * 例えばWindowsなら、`C:\microchip\harmony\v2_06\third_party`などです。
+ [リリース一覧](https://github.com/kimushu/tinythreads/releases)から必要なバージョンのzipやtarballを取得し、上記のフォルダに展開して下さい。
  * zipやtarballの代わりに、`third_party`フォルダ下でgitリポジトリを直接クローンしても構いません。
    * その場合は使用するバージョンのタグをチェックアウトしてください。masterブランチは開発途中の状態が含まれる場合があるため推奨しません。
  * `tinythreads`フォルダの中身だけではなく、フォルダ階層ごと展開してください。
  * フォルダの名前は必ず`tinythreads`にしてください。
+ 次のフォルダ構成になっているか確認してください。階層構成やフォルダ名が異なると、正しく動作しません。
  ```
  harmony/
    +-- vX_XX/
          +-- third_party/
                +-- tinythreads/
                      +-- README.md
                      +-- config/
                      +-- templates/
                      +-- TINYTH/
                      +--   : (省略)
  ```
+ `third_party/config/third_party.hconfig` をテキストエディタで開き、次の一行を`menu`～`endmenu`の間に挿入し、保存してください。
  ```
  source  "$HARMONY_VERSION_PATH/third_party/tinythreads/config/tinythreads.hconfig"
  ```
+ MPLAB IDE X で32-bit MPLAB Harmony Projectから生成されたプロジェクトを開き、Harmony Configuratorを起動してください。
  * まだプロジェクトが無い場合は、「使い方」の最初の手順で先にプロジェクトを作成してください。
+ 以下のように、「Third Party Libraries」内に「Use TinyThreads?」の項目が表示されていればインストール完了です。<br>
  ![](images/tth_in_harmony.png)

# 使い方
+ MPLAB IDE X で「File」→「New Projects...」から「32-bit MPLAB Harmony Project」を選択し、「Next」で進んでください。
+ プロジェクトの生成場所やデバイスの種類は任意です。適切に設定をして「Finish」でプロジェクトを作成してください。
+ プロジェクト作成直後にHarmony Configuratorが起動しますので、「Third Party Libraries」→「Use TinyThreads?」にチェックを入れてください。すぐ下にTinyThreadsの詳細設定を行う項目「TinyThreads Configuration」が追加されます。
+ 「TinyThreads Configuration」内の設定を設定してください。
+ 「Device & Project Configuration」→「Project Configuration」→「XC32 (Global Option)」→「xc32-ld
+ Generate Codeボタンを用いてコードを生成してください。

# 設定項目
Under construction...

# 制約
Under construction...
