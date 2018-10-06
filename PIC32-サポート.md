TinyThreadsはMIPS32(ISA r2以上)を採用したPIC32シリーズCPUに対応しています。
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
  ![](images/harmony_config.png)
+ 「Device & Project Configuration」→「Project Configuration」→「XC32 (Global Option)」→「xc32-ld」→「General」を開き、「Heap Size (bytes)」にヒープの容量を設定してください。TinyThreadsはmalloc/freeを使用するため、ヒープが必要です。
  * ヒープを最大限に確保する場合、`ヒープ容量 = デバイスのRAMサイズ - (Data Memoryの使用量 + メインスレッドのスタック確保サイズ)` で決定してください。Data Memoryの使用量はプロジェクトのコンパイルを行うとNavigatorウィンドウに表示されます。
  * 初回の設定値に見当がつかない場合、一旦ヒープ容量を0のまま後のステップに進み、コンパイルしてData Memoryの使用量を確認してから、再度Harmony Configuratorで設定し直しても問題ありません。ヒープ容量が0でもコンパイルは可能です。
+ Generate Codeボタンを用いてコードを生成してください。
+ プロジェクトのプロパティを開き、「XC32 (Global Options)」の「Additional Options」に`-newlib-libc`と設定してください。(もし「Use Legacy libc」にチェックがされている場合は、チェックを外してください。)
  * プロパティは、左側プロジェクト内容一覧のプロジェクト名を右クリックし「Properties」を選択すると開きます。
  ![](images/xc32ld_config.png)

# 設定項目
Under construction...

# 制約
* libcの種類としてはnewlibのみに対応します。デフォルトのlibcやLegacy libcには対応していません。
  * コンパイルオプションから-legacy-libcは外し、-newlib-libcを追加してください。
* XC32プロジェクトではデフォルトでヒープが設定されませんが、TinyThreadsはmalloc/freeを使用するためヒープが必要です。
  * Harmony ConfiguratorのXC32 (Global Options)からヒープサイズを設定してください。
  * プロジェクトのプロパティのxc32-ldから設定すると、Harmony Configuratorでコード生成する度に上書きされてしまうためご注意ください。
* v1.3時点では、ISA(Instruction Set Architecture) ModeはMIPS32のみ対応です。microMIPSには対応していません。
* Shadow register set利用時特有の制約
  * 同時に存在できるスレッドはShadow register setの個数が最大となります。これにはmain()関数が実行されるデフォルトスレッドと、動作すべきスレッドが無い場合に時間を消費するアイドルスレッドも含まれます。
    * 例えば、Shadow register setが7個の場合、`pthread_create()`で同時に生成できるスレッドはそこから2を引いた5個が最大です。
    * この制約のため、GPRセットを2個(つまりShadow registerは1個)しか持っていないPIC32MMシリーズなどでは、この機能を利用できません。
    * 同時生成スレッド数の上限を越えてスレッドを生成しようとすると、`pthread_create()`は`EAGAIN`を返して失敗します。
