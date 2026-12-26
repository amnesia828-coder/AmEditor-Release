# AmEditor

*English: AmEditor is a free text editor for Windows 11 with optional vi-style editing. See the [English summary](#english-summary) below.*

AmEditor ( アムエディタ ) は、Windows 11 向けのテキストエディターです。ふだんの Windows の編集操作に、vi の操作を重ねて使えます。GB 級の大きなテキストファイルや、複数の文書を並べての作業が得意です。

**[最新版をダウンロード](https://github.com/amnesia828-coder/AmEditor-Release/releases/latest)**　｜　[更新履歴](https://github.com/amnesia828-coder/AmEditor-Release/releases)　｜　[不具合の報告・要望](https://github.com/amnesia828-coder/AmEditor-Release/issues)

![AmEditor のメイン画面。タブ、行番号、構文の色分け、vi モードの表示](images/main.png)

## 主な機能

- 通常の編集と vi の操作 ( 移動、ビジュアル選択、`:` コマンド、検索・置換 ) を切り替えて使える
- **GB 級の大きなテキストファイル**を軽快に開いて、検索・置換・編集・Undo/Redo できる ( 1 GB・約 1,000 万行のファイルを数秒・省メモリで表示 )
- **タブ＆マルチウィンドウ管理**：タブの並べ替え、ドラッグでの別ウィンドウ切り離し・再合流、左右・上下・タイル配置に対応
- **タブ同士の差分比較 ( diff )**：タブを別のタブへドロップして 1 タブに統合表示でき、**比較したまま左右どちらでもリアルタイム編集**・差分ブロックごとの反映ができます ( 3.0.0 から行数・文字数の上限がなくなりました )
- **表示切替（分割／プレビュー）**：ツールバーの「表示切替」ボタンで `通常` → `分割（通常＋通常）` → `分割（通常＋プレビュー）` → `全画面（プレビュー）` を軽快に巡回（右クリックで直接選択・左右／上下切替も可能）。同一文書分割では片側を読み取り専用の参照スナップショットに固定もできます
- **CSV / TSV 双方向表ビュー**：`.csv` / `.tsv` を仮想化グリッドで表表示（上下／左右分割・表のみ）。表セルの編集が本文へ即座に 1 Undo として反映され、選択位置も表と本文で双方向に連動します
- **罫線ベクター連続描画＆ `BOX` モード（`Ctrl+Shift+B`）**：行間・文字間を広げても罫線が途切れません。通常編集 (`EDIT`)・`NAVIGATE` のどちらとも併用でき、ドラッグでの直線・四角枠描画、右ドラッグ／`Ctrl` 消去、選択範囲の枠囲み、枠壁固定入力＋`Tab` セル移動に対応します
- **Undo 履歴タイムライン（`Ctrl+Shift+H`）**：編集履歴を時系列で一覧し、任意の過去時点へのジャンプや、現在内容との非破壊 Diff 比較ができます（大規模操作は自動でディスクへ退避）
- **マルチカーソル（`Ctrl+D` / `Alt+クリック`）＆仮想桁矩形選択（`Alt+ドラッグ`）**：複数箇所の同時編集や、行の長さに縛られない矩形選択に対応
- **定義へ移動（`F12`）・利用場所検索（`Shift+F12`）・ジャンプ履歴（`Ctrl+-` / `Ctrl+Shift+-`）**
- **コマンドパレット（`Ctrl+Shift+P`）＆ブックマーク（`Ctrl+F2` / `F2` / `Shift+F2`）**
- **書式付きプレビュー**：Markdown・HTML・XML・JSON・YAML・CSV に対応（WebView2 ベース）。既定は「書式のみ」（外部画像を取得しない安全設定）で、必要に応じて「画像も表示」やプレビュー印刷を切り替えられます
- **目次 ( アウトライン ) ＆ブロック折りたたみ**：見出しや関数の一覧から移動でき、ルーラー左端の階層ボタン `[1][2][3]...` で階層ごとにまとめて開閉できます
- 構文の色分け（32 言語の「言語セット」同梱・複製して編集可能）、単語補完、ファイル横断検索 ( grep )、`.aem` マクロの録画・実行、統一印刷プレビュー、選択範囲の 16 進ダンプ表示
- 文字コード・BOM・改行コードの指定、改行混在の検知、外部変更の検知、クラッシュ復旧
- ルーラー形式の選択（目盛り / クラシック `----+----1----+----2...`）、折り返し、行末記号・全角空白・タブ表示、対応括弧フラッシュ、URL `Ctrl+クリック`、マウス「戻る／進む」ボタン（Undo / Redo）
- ファイルの関連付け（管理者権限不要・HKCU 単位でグループごとに選択可能）
- 表示言語は日本語と英語（インストール先の `locale` フォルダーのひな形から他言語も追加可能）
- 遊びの機能として、キャレットの位置をちびキャラが指し棒で指します ( 既定はオフ。絵はインストーラーで入れるかを選べます。**同梱の絵の描き換えは禁止です**。[利用規約の第4条](TERMS.md#4-禁止事項)参照 )

### 画面の例

**タブ同士の比較 ( diff )**：2つのタブを左右に並べて、追加・変更した行を色で示します。比較したまま、どちらも編集できます。 ( 画像は英語表示の例です )

![タブ同士の比較。左右に並べて、追加・変更した行を色で表示 ( 英語表示 ) ](images/diff.png)

**ファイル横断検索 ( grep )**：フォルダーの中のファイルを探し、結果の行から、その場所へ移動できます。

![grep の結果。ファイル名と行番号つきで、一致した行を一覧表示](images/grep.png)

**目次 ( アウトライン )**：見出しや関数の一覧を、左に出します。項目を選ぶと、その行へ移動します。Python のインデントや、Markdown・HTML の見出しは、ブロックとして折りたためます。

![目次。左に Python の def の一覧、右に本文。選んだ項目の行へ移動する](images/outline.png)

**言語セット**：色分けの語、コメントの記号、ブロックと目次の規則を、言語ごとに見て、複製して、直せます ( 設定画面の「言語セット」 ) 。標準の言語セットは、更新で元に戻るので、直すときは複製して使います。

![設定の言語セット。言語の一覧と、Python の色分けの語・コメントの記号・ブロックの規則](images/language-sets.png)

## vi を知らない方へ

vi の操作を知らなくても、そのまま使えます。起動すると、メモ帳と同じ感覚で打てる普通のエディターです。vi の操作は、使いたい人が、必要なときだけ重ねて使うものです。

試してみたい方のために、最初の一歩を書きます。

- **vi の操作に入る**：`Esc` を押します。画面の左下に、いまのモード ( `EDIT` / `NAVIGATE` ) が出ます。`NAVIGATE` 中は、文字は入力されません。
- **普通の入力に戻る**：`i` を押します ( カーソルの位置から入力できます ) 。
- **動く**：`h` 左、`j` 下、`k` 上、`l` 右。単語単位は `w` ( 次 ) と `b` ( 前 ) 、行頭は `0`、行末は `$`。
- **直す**：`x` で1文字削除、`dd` で1行削除、`yy` で1行コピー、`p` で貼り付け、`u` で取り消し、`.` で直前の編集を繰り返し。
- **保存して閉じる**：`:w` で保存、`:q` で閉じる、`:wq` で保存して閉じる。

もっと知りたいときは、メニューの「ヘルプ」→「使い方ヘルプ」または「vi モードヘルプ」を開いてください。

## 動作環境

- Windows 11 ( x64 )
- インストーラーでは、「ランタイム同梱版」 ( インストーラー約 55 MB。.NET 10 不要・既定 ) と、「ランタイム別版」 ( この PC の .NET 10 デスクトップ ランタイム ( x64 ) を使用 ) を選べます。AmEditor の動作確認は、ランタイム同梱版で行っています。無人インストールでは `/RUNTIME=self` ( 既定 ) 、`/RUNTIME=fd` ( ランタイム別版 ) で指定できます。
- 書式付きプレビューには、Microsoft Edge WebView2 ランタイムを使います ( Windows 11 には標準で入っています ) 。無くても、ほかの機能は使えます。

## インストールと更新

1. [最新版のページ](https://github.com/amnesia828-coder/AmEditor-Release/releases/latest)の **Assets** から `AmEditor-Setup-<版>.exe` をダウンロードします。
2. ダウンロードしたファイルを実行します。管理者権限は要りません ( 利用者ごとに `%LocalAppData%\Programs\AmEditor` へインストールします ) 。

更新するときも、新しいインストーラーを実行するだけです。設定 (`settings.json` / `keybindings.json`)、履歴、自作のマクロやマスコット画像は、そのまま残ります。

> **2.x から 3.0.0 へ更新するとき**
> - AmEditor 3.0.0 は内部設計と描画エンジンを **WPF / DirectWrite 基盤へ全面刷新** しました。これに伴い、設定ファイルの保存場所・形式が `config.amset` から `%AppData%\AmEditor\settings.json`（キーバインドは `keybindings.json`）へ新しくなっています。2.x で調整していたフォント・配色・表示設定などは、初回起動後に「設定」画面から改めて設定してください。
> - `mascot` フォルダーの自作画像や `macros` フォルダーの `.aem` マクロは、そのまま残ります。

> **「Windows によって PC が保護されました」と出たとき**
> インストーラーにはコード署名をしていないため、Windows の SmartScreen がこの画面を出すことがあります。「詳細情報」を押し、「実行」を選ぶと続けられます。心配なときは、リリースのページにある SHA-256 の値と、ダウンロードしたファイルの値 ( PowerShell で `Get-FileHash <ファイル>` ) が一致するかを確かめてください。

アンインストールは、Windows の「設定」→「アプリ」から行えます。

## よくある質問

**vi を知らなくても使えますか。**
使えます。上の「vi を知らない方へ」をご覧ください。

**管理者権限は要りますか。**
要りません。利用者ごとにインストールします。

**会社の PC に入れてもよいですか。台数に制限はありますか。**
個人でも仕事でも、無料で使えます。台数の制限もありません。ただし、会社や学校など、それぞれの組織の規則は守ってください。組織の中で配る場合の条件は、[利用規約の第3条](TERMS.md#3-配布)をご覧ください。

**AmEditor は、インターネットに通信しますか。**
AmEditor 自体には、更新の確認などの通信機能はありません。通信や外部の起動が起きるのは、次の場合だけです。

- 文章中の URL を `Ctrl` を押しながらクリックしたとき、または「AmEditor について」等のリンクをクリックしたとき ( 既定のブラウザー、またはメールソフトを起動します ) 。
- プレビューを「画像も表示」にしたとき。文書に書かれた画像の参照先から、画像を取得します ( 外部の画像は、開くだけで取得されます ) 。「書式のみ」では、画像を読み込まず、通信しません。受け取った Markdown を開くときは、「書式のみ」のままにしてください。

更新の確認は自動では行いません。新しい版は、このページの最新版から入手してください。

**言語ごとの色分けや、コメントの記号を変えたいのですが。**
メニューの「設定」→「言語セット (.langset) / 拡張子マップ...」です。言語を選んで、色分けの語・コメントの記号・ブロックと目次の規則を直せます。標準の言語セットは更新で元に戻るので、直すときは複製して別の名前で使ってください。

**設定はどこで変えますか。表示言語を英語に ( 日本語に ) したいのですが。**
メニューの「設定」→「設定 (settings.json)...」（`Ctrl+,`）です。表示言語を変更したあとは、AmEditor を起動し直すと反映されます。日本語と英語のほかの言語を足したいときは、インストール先の `locale\README.txt` をご覧ください。

**インストールのときに「Windows によって PC が保護されました」と出ました。**
「[インストールと更新](#インストールと更新)」の注意書きをご覧ください。

**ちびキャラの絵を、描き換えて使ってもよいですか。**
同梱の絵の描き換えや、描き換えたものを配ることは、禁止です ( [利用規約の第4条](TERMS.md#4-禁止事項) ) 。絵を削除するのは自由で、ご自分で描いた絵を `mascot` フォルダー ( `AmEditor.exe` の隣 ) に置いて使うのも自由です。

**不具合を見つけました。要望があります。**
次の「不具合の報告・要望」から、お知らせください。

## 不具合の報告・要望

[Issues](https://github.com/amnesia828-coder/AmEditor-Release/issues) で受け付けています。「New issue」から、「不具合の報告」か「機能の要望」を選んでください。投稿には GitHub のアカウントが必要です。

報告の前に、同じ内容がすでに挙がっていないか、Issues の一覧で探してみてください。

GitHub のアカウントがない場合は、メール ( freewaresupport@amnesia.to ) でも連絡できます。返信が迷惑メールのフォルダーに入ることがあるので、`@amnesia.to` からのメールを受信できるようにしておいてください。

## 作者への応援

AmEditor は無料でお使いいただけます。気に入っていただけたら、応援してもらえると嬉しいです。Amazon.co.jp の Amazon ギフトカード ( Eメールタイプ、宛先: `donate@amnesia.to` ) などもとても励みになります（もちろん任意で、贈っていただかなくても機能や対応は一切変わりません）。

## このリポジトリについて

このリポジトリは、AmEditor の配布と、利用者からの報告の受付のためのものです。ソースコードはここにはありません。

作者の note：https://note.com/amnesia828 ( AmEditor の紹介や、作った話を書いています )

## English summary

**AmEditor** is a free text editor for Windows 11 (x64), rebuilt in v3.0.0 on a WPF / DirectWrite architecture with a Piece Tree + paged backing store. It works like Notepad out of the box, and you can layer vi-style editing (movement, visual selection, `:` commands, search and replace) on top whenever you want it.

- **Download:** [Latest release](https://github.com/amnesia828-coder/AmEditor-Release/releases/latest) → get `AmEditor-Setup-<version>.exe` from **Assets**.
- **What's new in 3.0.0:**
  - **Rebuilt WPF / DirectWrite + Piece Tree core:** opens GB-class files (1 GiB / 10M+ lines) in seconds with low memory usage and instant Undo/Redo backed by disk journaling.
  - **Live-editable Diff without size limits:** drag a tab onto another tab to compare side-by-side in a single tab and edit either side live.
  - **Unified 4-mode View Switch (Split / Preview):** cycle cleanly through `Editor` → `Same-Document Split` → `Preview Split` → `Preview Fullscreen`, with horizontal/vertical orientation switching and preserved split ratios.
  - **CSV / TSV bidirectional table view:** virtualized grid synced live with the text buffer (horizontal/vertical split or table-only).
  - **Vector box-drawing & orthogonal `BOX` mode (`Ctrl+Shift+B`):** continuous line/frame drawing and fixed-border cell typing usable alongside both `EDIT` and `NAVIGATE` modes.
  - **Modern editing tools:** Undo history timeline (`Ctrl+Shift+H`), multi-cursor (`Ctrl+D` / `Alt+Click`), virtual-column box selection (`Alt+Drag`), go-to-definition / find references (`F12` / `Shift+F12`), command palette (`Ctrl+Shift+P`), bookmarks (`Ctrl+F2` / `F2`), and selectable classic ruler (`----+----1----+----2...`).
- **Updating from 2.x to 3.0.0:** configuration moved from `config.amset` to `%AppData%\AmEditor\settings.json` (and `keybindings.json`). Please re-apply your preferred font/colors in Settings after updating. Your `mascot` images and `macros` files are preserved.
- **Requirements:** Windows 11 (x64). The installer offers a bundled-runtime edition (default, ~55 MB installer, no separate .NET install required) or a runtime-dependent edition (uses the PC's .NET 10 Desktop Runtime x64). Silent installs accept `/RUNTIME=self` or `/RUNTIME=fd`. No administrator rights are needed.
- **Formatted preview:** Markdown, HTML, XML, JSON, YAML, and CSV rendered via Windows' Microsoft Edge WebView2 Runtime. Defaults to "text formatting only" (no external image network access).
- **If Windows SmartScreen says "Windows protected your PC":** the installer is not code-signed. Click "More info", then "Run anyway". Verify the download by comparing the release page's SHA-256 with `Get-FileHash <file>` in PowerShell.
- **Terms:** Free for individuals and organizations, personal or commercial use, with no limit on installations. Do not redistribute modified copies; distribute only through this page (internal organizational deployment is permitted under conditions). Provided "as is" without warranty. The Japanese text of the [Terms of Use](TERMS.md) is authoritative; an [English reference translation](TERMS.en.md) is also provided.
- **Character art (optional):** a small character can point at the caret (off by default, optional in the installer). **Please do not redraw the bundled art** ([Terms, Section 4](TERMS.en.md#4-prohibited-conduct)). Deleting it or placing your own images in the `mascot` folder is fine.
- **Bug reports and requests:** please use [Issues](https://github.com/amnesia828-coder/AmEditor-Release/issues) (or email `freewaresupport@amnesia.to` if you don't have a GitHub account).
- **Support the author (optional):** AmEditor is free. If you enjoy using it, voluntary support such as an Amazon.co.jp eGift Card (`donate@amnesia.to`) is always appreciated, though completely optional.

## 利用規約

利用条件は[利用規約](TERMS.md)をご確認ください ( [英語の参考訳](TERMS.en.md) ) 。

© 2026 amnesia828

同梱ソフトと適用ライセンスは[利用規約の第6条](TERMS.md#6-本ソフトに含まれる他者のソフトウェア)をご覧ください。
