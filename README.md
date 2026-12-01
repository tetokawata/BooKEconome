# 計量経済学Basics

「川田恵介 計量経済学Basics(ライブラリ経済学Basics & Frontier 11, 新世社) 」のサポートページです。
同書の詳細は以下の出版社の公式ページを参照ください

- [新世社のサイト](https://saiensu.co.jp/search/?isbn=978-4-88384-445-6&y=2026)

本ページでは、以下の内容を提供します

- Rによる実習について, 環境設定のサポート

- 教科書中のRでの実習についての, example code

    - [example codeフォルダへのリンク](https://github.com/tetokawata/BooKEconome/tree/main/example_code)

- 練習問題の想定回答 

    - [想定回答へのリンク](https://github.com/tetokawata/BooKEconome/blob/main/answer.md)

- 現時点で判明/指摘いただいた間違いについての正誤表

    - [正誤表へのリンク](https://github.com/tetokawata/BooKEconome/blob/main/errata.md)


# Rの設定

1. **Comprehensive R Archive Network** より、自身のPCのOS (Windows/Mac/Linux) に適合した, **R** (統計的な計算を行うための無料アプリ) をダウンロードしてください (URLは以下です)。 **Rを必ず最初にインストールしてください**。

    - https://cran.r-project.org/

        - **Windowsの場合**: `Download R for Windows`をクリック後、`install R for the first time`をクリックしてダウンロードしてください。

        - **Macの場合**: `Download R for macOS`をクリック後、ご自身のMacのチップ（`Apple Silicon`か`Intel`か）に適合したファイルをダウンロードしてください。

    - ダウンロード終了後は、ファイルを開き, 画面表示に従ってインストールを行なってください。

2. Rは単体でも利用できますが, 統合開発環境 (コードの補完など, Rによるコーディングを補助するアプリ) を用いることで、快適に分析を進めることができます。本書では十分な実績のあるアプリである、`Rstudio`を利用を推奨します^[他の選択肢としては, `vs-code`, `positron`, `zed` などがあります。]。開発元であるPosit社のページから,  ダウンロードをしてください (URLは以下です)。

    - https://posit.co/download/rstudio-desktop/

        - 画面をスクロールした一番最後にある`Download RStudio`をクリックしてください。

        - 移動したページで`Download for "あなたのPCのOS名"`ボタンをクリックしてください。

    - ダウンロード終了後は、ファイルを開き, 画面表示に従ってインストールを行なってください。

3. 上記の作業を終えると, `Rstudio`というアプリを起動できます。

# Rstudioの画面

`Rstudio`を起動すると, 以下の画面が表示されます;

<img src="image/screen_first.png" width="600" alt="RStudioの初期画面">

`ctr + shit + N`を同時に押して、新しい(スクリプト)ファイルを開いてください^[`Rstudio`では, スクリプトファイル以外にも, `Quarto Document`ファイルなど, 他の選択肢もあります。]。

<img src="image/screen.png" width="600" alt="RStudioの初期画面">

以上の画面は大きく４分割されており、それぞれの画面に以下の役割があります。

| 名称 | 位置(初期設定) | 役割 |
|---|---|---|
| ソース | 左上 | スクリプトを書く |
| コンソール | 左下 | コードを実行し結果を見る |
| 環境 | 右上 | 作成した変数やデータを確認する |
| ファイル/プロット | 右下 | ファイル一覧、グラフ、ヘルプの表示 |

まずはソース (左上) に, `1 + 1`と打ち込んで, `ctr + A` (Macの場合は, `command + A`) を押した後に, `ctr + Enter` (Macの場合は, `command + Enter`) を押してください。

````r
1 + 1
````

コンソール (左下)に以下が表示されるはずです;

````text
2
````

<img src="image/scree_cal.png" width="600" alt="RStudioの初期画面">

# Project folderの設定

Rで何らかのデータ分析プロジェクトを行う際には、プロジェクト専用のフォルダー (`Project Folder`) を作成することをおすすめします。
`Rstudio`では`Project Folder`を以下の画面にある`New Project`をクリックし, 以下の手順で作成できます:

1. 画面左上の`File` -> `New Project`をクリック

2. `New Directory` -> `New Project` をクリック

3. 以下の画面の`Directory Name`にフォルダーの名前 (スペースなどを含めない英語のみの名前を推奨します)を入力し, `Create Project`をクリック

## スクリプトファイルの保存

`Rstudio`で作成したスクリプトファイルは、基本的には`Project folder`に保存されます。
例えば, 先ほどの`1 + 1`と打ち込んだファイルを, `ctr + S` (Macでは`command + S`) を押した後, `test.R`という名前で保存してみください。
ファイル (画面左下)に`test.R`と表示されるはずです。

# Packageの整備

Rをインストールした後は, packageと呼ばれる追加プログラムをインストールすることを推奨します。
packageのインストールには複数の方法がありますが、ここでは`pak` packageを活用する方法を推奨します。

1. Rに同梱されている`install.package`関数を用いて, `pak` package (packageをインストールするためのpackage)をインストールします。コンソール (左下) に以下を打ち込んで, `Enter`を押してください。

````r
install.packages("pak")
````

なお利用しているPCの環境によっては, 以下の手順は、失敗する場合があります。その場合は`remotes` package (packageをインストールするための代替package)をインストールして、試してみてください。

````r
install.packages("remotes")
````


2. `pak` packageに収録されている`pak`関数を用いて, `tidyverse`をインストールします。コンソール (左下) に以下を打ち込んで, `Enter`を押してください。

````r
pak::pak("tidyverse")
````

または

````r
remotes::install_github("tidyverse")
````

3. 実習用データが収録されている。コンソール (左下) に以下を打ち込んで, `Enter`を押してください。

````r
pak::pak("tetokawata/data4kawata")
````

または

````r
remotes::install_github("tetokawata/data4kawata")
````

以上をインストールすれば, 最初の実習を行うことができます。

4. 他の実習については、追加のpackageが必要です。以下のファイルを参考に、適宜インストールしてみてください。

- [追加packageインストールへのリンク](https://github.com/tetokawata/BooKEconome/blob/main/packages.md)

本書内での実習用コード例は, 以下のフォルダ内のコードを参照してください (章別にスクリプトファイルを分けています)

- [example codeフォルダへのリンク](https://github.com/tetokawata/BooKEconome/tree/main/example_code)