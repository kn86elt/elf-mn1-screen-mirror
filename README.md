# ELF-MN1 Screen Mirror

ソニーの空間再現ディスプレイ ELF-MN1 に、別のモニターやウィンドウの好きな範囲を映す Windows アプリです。
見る人の顔の位置と距離に合わせて、映す範囲が動きます（近づくと拡大、遠ざかると縮小、頭を右に動かすと範囲も右へ）。

個人が作成している非公式のアプリです。Sony とは関係がなく、承認も受けていません。

## 表示方式

- **平面表示**: ELF-MN1 の正面に、元の絵の縦横比のまま平らに出します。文字を読むのに向いています。顔の位置で範囲が動きます。
- **立体の板**: ELF-MN1 の中に板を置き、そこに貼ります。選んだ範囲がパネルに合い、その外側も板として続くので、角度を変えてのぞき込むと周りが見えます。

どちらの方式でも、範囲をマウスカーソルに追従させられます（「操作」タブ、または Ctrl + Alt + P）。

## ミラー元

- **モニター**: デスクトップ全体から範囲を選びます。このアプリの調整画面もミラーに映ります。
- **ウィンドウ**: 開いているウィンドウを 1 つ選びます。そのウィンドウの中身だけを映すので、手前に重なった窓は映りません。

## ダウンロード

[Releases](https://github.com/kn86elt/elf-mn1-screen-mirror/releases) から `ELF-MN1-ScreenMirror-<版>-windows-x64.zip` を取り、すべて展開して `ELF-MN1-ScreenMirror.exe` を開きます。
署名のないアプリのため、初めて開くときに Windows の警告が出ることがあります。リリースのページにある SHA-256 で、同じファイルであることを確かめてください。

試用版です。ELF-MN1 の実機では、接続、表示、色補正を確かめています。

## 必要なもの

- Windows 10 / 11（64 ビット）、Direct3D 11 が使える GPU
- ELF-MN1 と、Sony の [Spatial Reality Display Settings と Runtime](https://xyn.sony.net/ja/developer/setup/spatial-reality-display-mini/download-info2)（3.0.0 以降）

## 使い方

調整画面の「操作」タブで、ミラー元と範囲を選びます。範囲はドラッグで動かし、辺と角で大きさを変え、ホイールで広く・狭くします。
ほかのアプリを使っている間も、Ctrl + Alt と組み合わせたキーで範囲を動かせます。操作の一覧は、調整画面の「ヘルプ」タブにあります。

## 使っているもの

- **画面とウィンドウの取り込み**: [uWindowCapture](https://github.com/hecomi/uWindowCapture)（hecomi さん、MIT License）。モニターやウィンドウの中身を取り込むのに使っています。
- **ELF-MN1 への表示と顔の追従**: Sony の Spatial Reality Display Unity Plugin。

どちらも配布する zip に入っています。

## ライセンス

[MIT License](LICENSE)。zip に入っているもののライセンスは、zip の `THIRD-PARTY-NOTICES.txt` にあります。

ELF-MN1 は Sony の製品です。製品名は、対象の機器を示すためだけに使っています。
