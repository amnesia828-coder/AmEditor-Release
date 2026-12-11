# AmEditor

*English: AmEditor is a free text editor for Windows 11 with optional vi-style editing. See the [English summary](#english-summary) below.*

AmEditor ( アムエディタ ) は、Windows 11 向けのテキストエディターです。ふだんの Windows の編集操作に、vi の操作を重ねて使えます。大きなテキストファイルや、複数の文書を並べての作業が得意です。

**[最新版をダウンロード](https://github.com/amnesia828-coder/AmEditor-Release/releases/latest)**　｜　[更新履歴](https://github.com/amnesia828-coder/AmEditor-Release/releases)　｜　[不具合の報告・要望](https://github.com/amnesia828-coder/AmEditor-Release/issues)

![AmEditor のメイン画面。タブ、行番号、構文の色分け、vi モードの表示](images/main.png)

## 主な機能

- 通常の編集と vi の操作 ( 移動、ビジュアル選択、`:` コマンド、検索・置換 ) を切り替えて使える
- GB 級の大きなテキストファイルを開いて、検索・置換できる
- タブと文書ウィンドウ ( MDI ) 、タブ同士の比較 ( diff ) 。比較したまま編集できる ( 比較できるのは、合計 10 万行・300 万文字までです。それより大きいファイルは、開く・検索・置換だけ使えます )
- 文字・行・矩形の選択、元に戻す／やり直し、自動インデント
- 本文の右クリックメニュー。ダブルクリックで、語や URL をまとめて選択できます
- 文字コード・BOM・改行コードの指定、外部での変更の検知、自動バックアップ
- 構文の色分け、grep、印刷、選択範囲の16進表示。色分けの語・コメントの記号・ブロックと目次の規則は、言語ごとの「言語セット」にまとまっていて、環境設定の画面で、見て、複製して、直せます ( 拡張子との関連付けも、表で変えられます )
- 単語補完：入力中に、2 文字以上打って手を止めると、候補のリストが出ます ( 最近打った語、開いたファイルの語、言語セットの語の順。`Tab` で確定。環境設定でオフにできます )
- 色分けの語を 2 つのグループ ( キーワードとキーワード2 ) に分けて、それぞれ色と太字を選べます ( たとえば、PowerShell の予約語とコマンドレット )
- ファイルの関連付けを、環境設定でグループごとに選べます。テキストの拡張子は「プログラムから開く」の候補に AmEditor が加わり、`.bat` などの実行する拡張子は、実行はそのままで、右クリックに「AmEditor で編集」が加わります ( テキストの拡張子の右クリックの項目は任意 ) 。インストーラーでは「推奨 1」「推奨 2」「あとで行う」の 3 択です。ダブルクリックで開くアプリ ( 既定のアプリ ) は、利用者が Windows の画面で選びます
- 折り返し、行番号、ルーラー、行末記号・全角空白・タブの表示、ブロックの折りたたみ
- タブを右クリックして、そのタブだけの表示 ( 行番号、ルーラー、折り返し、ブロックライン、目次、プレビューなど ) や、タブ幅、正規表現の種類を切り替えられる ( タブを閉じると、既定に戻ります。ずっと使う値は、環境設定の「新しく開くタブの既定値」で決めます )
- `.aem` マクロの実行と録画
- 目次 ( アウトライン ) ：見出しや関数の一覧から、その場所へ移動できます。Markdown・HTML の見出しと、Python のインデントは、ブロックとして折りたためます
- 同じ文書の分割表示 ( 左右・上下 ) 。片方を、読み取り専用の参照コピーにもできる
- 最近使ったファイルのピン止め ( お気に入りファイル )
- 文字種・文字幅の変換 ( 全角・半角、かな ) 、行頭・行末の空白の削除、タブと空白の置き換え ( `:retab` )
- 外部コマンドとの連携 ( `:r !コマンド` で出力を挿入、`:範囲!コマンド` で範囲を加工 ) 
- 書式付きプレビュー ( 読み取り専用。編集しながら、右に表示 ) 。Markdown に加えて、拡張子から HTML・XML・JSON・YAML を選びます ( XML・JSON・YAML は折りたたみ式の木で表示 ) 。画像は、書式のみ ( 読み込まない ) と、画像も表示 ( 文書の参照先から取得 ) を選べる。約400万文字を超える文書では、プレビューは出ない
- 表示言語は日本語と英語。ほかの言語は、インストール先の `locale` フォルダーにあるひな形を訳して置くと、足せます ( 訳の無い所は英語で表示します )
- 遊びの機能として、キャレットの位置を、ちびキャラが指し棒で指します ( 既定はオフ。絵はインストーラーで入れるかを選べます。**同梱の絵の描き換えは禁止です**。[利用規約の第5条](TERMS.md#5-禁止事項)参照 )

### 画面の例

**タブ同士の比較 ( diff )**：2つのタブを左右に並べて、追加・変更した行を色で示します。比較したまま、どちらも編集できます。 ( 画像は英語表示の例です )

![タブ同士の比較。左右に並べて、追加・変更した行を色で表示 ( 英語表示 ) ](images/diff.png)

**ファイル横断検索 ( grep )**：フォルダーの中のファイルを探し、結果の行から、その場所へ移動できます。

![grep の結果。ファイル名と行番号つきで、一致した行を一覧表示](images/grep.png)

**目次 ( アウトライン )**：見出しや関数の一覧を、左に出します。項目を選ぶと、その行へ移動します。Python のインデントや、Markdown・HTML の見出しは、ブロックとして折りたためます。

![目次。左に Python の def の一覧、右に本文。選んだ項目の行へ移動する](images/outline.png)

**言語セット**：色分けの語、コメントの記号、ブロックと目次の規則を、言語ごとに見て、複製して、直せます ( 環境設定の「言語セット」 ) 。標準の言語セットは、更新で元に戻るので、直すときは複製して使います。

![環境設定の言語セット。言語の一覧と、Python の色分けの語・コメントの記号・ブロックの規則](images/language-sets.png)

## vi を知らない方へ

vi の操作を知らなくても、そのまま使えます。起動すると、メモ帳と同じ感覚で打てる普通のエディターです。vi の操作は、使いたい人が、必要なときだけ重ねて使うものです。

試してみたい方のために、最初の一歩を書きます。

- **vi の操作に入る**：`Esc` を押します。画面の左下に、いまのモード ( 通常／vi ) が出ます。vi の操作中は、文字は入力されません。
- **普通の入力に戻る**：`i` を押します ( カーソルの位置から入力できます ) 。
- **動く**：`h` 左、`j` 下、`k` 上、`l` 右。単語単位は `w` ( 次 ) と `b` ( 前 ) 、行頭は `0`、行末は `$`。
- **直す**：`x` で1文字削除、`dd` で1行削除、`yy` で1行コピー、`p` で貼り付け、`u` で取り消し。
- **保存して閉じる**：`:w` で保存、`:q` で閉じる、`:wq` で保存して閉じる。

もっと知りたいときは、メニューの「ヘルプ」→「使い方ヘルプ」を開いてください。練習用の行が付いた文書が開くので、実際にキーを試せます。

## 動作環境

- Windows 11 ( x64 )
- インストーラーでは、「ランタイム同梱版」 ( 約 113 MB。.NET は不要。既定 ) と、「ランタイム別版」 ( 約 3 MB。この PC の .NET 10 のデスクトップ ランタイム ( x64 ) を使います ) を選べます。AmEditor の動作確認は、ランタイム同梱版で行っています。ランタイム別版は、お使いの .NET の版によって、動かない機能が出る可能性があります。無人インストールでは `/RUNTIME=self` ( 既定 ) 、`/RUNTIME=fd` ( ランタイム別版 ) で指定できます。
- 書式付きプレビューには、Microsoft Edge WebView2 ランタイムを使います ( Windows 11 には標準で入っています ) 。無くても、ほかの機能は使えます。

## インストールと更新

1. [最新版のページ](https://github.com/amnesia828-coder/AmEditor-Release/releases/latest)の **Assets** から `AmEditor-Setup-<版>.exe` をダウンロードします。
2. ダウンロードしたファイルを実行します。管理者権限は要りません ( 利用者ごとにインストールします ) 。

更新するときも、新しいインストーラーを実行するだけです。設定 ( `config.amset` ) と履歴、自分で作ったマクロは、そのまま残ります。

> **1.x から 2.0.0 へ更新するとき ( 互換が切れる点があります )**
> - 色分け・コメント・ブロックの定義の仕組みを、「言語セット」に作り直しました。1.x で自分で直した定義 ( `keywords`・`comments`・`blocks` のフォルダー ) と、環境設定の古い項目 ( 拡張子ごとの関連付けなど ) は、読まれなくなります。必要なら、環境設定の「言語セット」で、作り直してください。
> - `:set` の書き方を変えました ( `:set nonumber` は、`:set number=off` へ ) 。古い書き方は、エラーになります。マクロ ( `.aem` ) に古い書き方があれば、直してください。
> - くわしくは、[2.0.0 のリリースノート](https://github.com/amnesia828-coder/AmEditor-Release/releases/tag/v2.0.0)をご覧ください。

> **「Windows によって PC が保護されました」と出たとき**
> インストーラーにはコード署名をしていないため、Windows の SmartScreen がこの画面を出すことがあります。「詳細情報」を押し、「実行」を選ぶと続けられます。心配なときは、リリースのページにある SHA-256 の値と、ダウンロードしたファイルの値 ( PowerShell で `Get-FileHash <ファイル>` ) が一致するかを確かめてください。

アンインストールは、Windows の「設定」→「アプリ」から行えます。

## よくある質問

**vi を知らなくても使えますか。**
使えます。上の「vi を知らない方へ」をご覧ください。

**管理者権限は要りますか。**
要りません。利用者ごとにインストールします。

**会社の PC に入れてもよいですか。台数に制限はありますか。**
個人でも仕事でも、無料で使えます。台数の制限もありません。ただし、会社や学校など、それぞれの組織の規則は守ってください。組織の中で配る場合の条件は、[利用規約の第4条](TERMS.md#4-配布)をご覧ください。

**AmEditor は、インターネットに通信しますか。**
AmEditor 自体には、更新の確認などの通信機能はありません。通信や外部の起動が起きるのは、次の場合だけです。

- 文章中の URL を `Ctrl` を押しながらクリックしたとき ( 既定のブラウザー、またはメールソフトを起動します ) 。
- プレビューを「画像も表示」にしたとき。文書に書かれた画像の参照先から、画像を取得します ( 外部の画像は、開くだけで取得されます ) 。「書式のみ」では、画像を読み込まず、通信しません。受け取った Markdown を開くときは、「書式のみ」のままにしてください。

更新の確認は自動では行いません。新しい版は、このページの最新版から入手してください。

**言語ごとの色分けや、コメントの記号を変えたいのですが。**
メニューの「設定」→「環境設定」の「言語セット」です。言語を選んで、色分けの語・コメントの記号・ブロックと目次の規則を、直せます。標準の言語セットは、更新で元に戻るので、直すときは、［複製］して、別の名前で使ってください。拡張子と言語セットの対応は、同じ画面の表で変えられます。

**設定はどこで変えますか。表示言語を英語に ( 日本語に ) したいのですが。**
メニューの「設定」→「環境設定」です。表示言語は、「外観」の先頭にあります。変更は、AmEditor を起動し直したあとに反映されます。初期値は、OS の言語に従います。日本語と英語のほかの言語を足したいときは、インストール先の `locale\README.txt` をご覧ください。

**インストールのときに「Windows によって PC が保護されました」と出ました。**
「[インストールと更新](#インストールと更新)」の注意書きをご覧ください。

**ちびキャラの絵を、描き換えて使ってもよいですか。**
同梱の絵の描き換えや、描き換えたものを配ることは、禁止です ( [利用規約の第5条](TERMS.md#5-禁止事項) ) 。絵を削除するのは自由で、ご自分で描いた絵を `mascot` フォルダー ( `AmEditor.exe` の隣 ) に置いて使うのも自由です。絵の名前や大きさの決まりは、[最新版のリリースページ](https://github.com/amnesia828-coder/AmEditor-Release/releases/latest)に書いてあります。

**不具合を見つけました。要望があります。**
次の「不具合の報告・要望」から、お知らせください。

## 不具合の報告・要望

[Issues](https://github.com/amnesia828-coder/AmEditor-Release/issues) で受け付けています。「New issue」から、「不具合の報告」か「機能の要望」を選んでください。投稿には GitHub のアカウントが必要です。

報告の前に、同じ内容がすでに挙がっていないか、Issues の一覧で探してみてください。

GitHub のアカウントがない場合は、メール ( freewaresupport@amnesia.to ) でも連絡できます。返信が迷惑メールのフォルダーに入ることがあるので、`@amnesia.to` からのメールを受信できるようにしておいてください。

## 作者への応援

応援の位置づけ、方法、送付先は[利用規約の第3条](TERMS.md#3-作者への応援)をご覧ください。

## このリポジトリについて

このリポジトリは、AmEditor の配布と、利用者からの報告の受付のためのものです。ソースコードはここにはありません。

作者の note：https://note.com/amnesia828 ( AmEditor の紹介や、作った話を書いています )

## English summary

**AmEditor** is a text editor for Windows 11 (x64). It works like Notepad out of the box, and you can layer vi-style editing (movement, visual selection, `:` commands, search and replace) on top whenever you want it. It opens very large text files (GB class), compares tabs side by side, shows the same document in a split view, has an outline pane, and supports syntax highlighting (defined per language as an editable "language set"), grep, macros and printing. The UI is available in Japanese and English. A right-click menu in the text area, and double-click to select a word or a whole URL.

- **Download:** [Latest release](https://github.com/amnesia828-coder/AmEditor-Release/releases/latest) → get `AmEditor-Setup-<version>.exe` from **Assets**.
- **Updating from 1.x to 2.0.0 (some compatibility breaks):** syntax definitions were rebuilt as "language sets" (Preferences → Language Sets). Your own `keywords`, `comments` and `blocks` folders and the old related Preferences items are no longer read, so recreate them as language sets if you need them. The `:set` syntax changed (`:set nonumber` is now `:set number=off`); old forms are errors, so fix any macros (`.aem`) that use them. Your settings, history and macros are kept. See the [2.0.0 release notes](https://github.com/amnesia828-coder/AmEditor-Release/releases/tag/v2.0.0).
- **Per-tab view settings (right-click a tab):** toggle line numbers, ruler, word wrap, block lines, outline and preview for that tab only, and change its tab width and regex flavor. They return to the defaults when the tab is closed; set lasting values in Preferences ("Defaults for new tabs"). This replaces the old "This tab only..." dialog.
- **Word completion:** after you type 2 or more characters and pause, a suggestion list appears (recently typed words, words in the opened file, then language-set words). Press `Tab` to accept; it can be turned off in Preferences, and a completion key (`Ctrl+Space` or `Ctrl+J`) shows it on demand.
- **Two keyword colors and bold:** language sets can split their words into two groups (keywords and keyword 2, e.g. PowerShell reserved words and cmdlets), each with its own color and an optional bold.
- **File associations:** choose extensions by group in Preferences. Text types are added to "Open with"; executable types (`.bat` etc.) keep running as before and get an "Edit with AmEditor" right-click item (optional for text types). The installer offers "Recommended 1", "Recommended 2" or "Later". You choose the default app (what double-click opens) in Windows.
- **Comparison (diff) size limit:** diff works on up to 100,000 lines and 3,000,000 characters in total (both tabs together). Larger files can still be opened, searched and replaced; AmEditor refuses to compare them and shows a message.
- **Requirements:** Windows 11 (x64). The installer lets you choose the bundled-runtime edition (about 113 MB; .NET is not needed; the default; AmEditor is fully tested with this one) or a runtime-dependent edition (about 3 MB; uses the .NET 10 Desktop Runtime (x64) on your PC; some features may not work depending on your .NET version). For silent installs, use `/RUNTIME=self` (default) or `/RUNTIME=fd` (runtime-dependent). No administrator rights are needed; it installs per user. To update, run the new installer.
- **Formatted preview (read-only):** show a formatted preview of the current tab in its right half while you edit (View → Preview, or `:preview`). Markdown, plus HTML, XML, JSON and YAML chosen by file extension (XML, JSON and YAML as a collapsible tree). Images are off by default ("text formatting only", no network access); "with images" loads what the text refers to, including external URLs, so keep the default for Markdown you received. It is not shown for documents over about 4 million characters. It uses the Microsoft Edge WebView2 Runtime that ships with Windows 11.
- **If Windows SmartScreen says "Windows protected your PC":** the installer is not code-signed. Click "More info", then "Run anyway". To verify the download, compare the SHA-256 value shown on the release page with the output of `Get-FileHash <file>` in PowerShell.
- **Terms:** Free for individuals and organizations, personal or commercial use, with no limit on installations. Please do not redistribute modified copies, and distribute only through this page (redistribution inside your own organization is allowed under conditions). The software is provided "as is" without warranty. The Japanese text of the [Terms of Use](TERMS.md) is authoritative; an [English reference translation](TERMS.en.md) is provided and is not legally binding.
- **Character art (optional, just for fun):** a small character can point at the caret. It is off by default, and you choose whether to install the art in the installer. **Please do not redraw the bundled art** or distribute redrawn versions (Section 5 of the terms). Deleting it, or using art you drew yourself (put it in the `mascot` folder next to `AmEditor.exe`), is entirely fine.
- **English UI:** the English screens were translated by the author and have **not** been reviewed by a native English speaker. If you find something odd, please let us know.
- **Other UI languages:** Japanese and English are built in. To add another language, translate the template in the `locale` folder of the installation (see `locale\README.txt`); untranslated items are shown in English.
- **Bug reports and requests:** please use [Issues](https://github.com/amnesia828-coder/AmEditor-Release/issues) (a GitHub account is required). Both Japanese and English are welcome; replies are mainly in Japanese, with short English where possible. No response or fix is guaranteed. Without a GitHub account you can write to freewaresupport@amnesia.to. Replies may land in your spam folder, so please allow mail from `@amnesia.to`.
- **Support the author (optional):** if you like AmEditor, you can send an Amazon.co.jp eGift Card (these are country-specific and may not be available outside Japan; there is no need to send anything); it is a voluntary gift, not payment, and does not change features or support. See [Terms, Article 3](TERMS.en.md#3-supporting-the-author).

## 利用規約

利用条件は[利用規約](TERMS.md)をご確認ください ( [英語の参考訳](TERMS.en.md) ) 。

© 2026 amnesia828

同梱ソフトと適用ライセンスは[利用規約の第7条](TERMS.md#7-本ソフトに含まれる他者のソフトウェア)をご覧ください。
