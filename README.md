# D&D Works 2026

**Markdown で、設計書からスライドまで。**

Markdown で設計書やスライドを書き、図や数式を入れて HTML / PDF に出力できる、Windows 用の日本語テキストエディタです。1998 年の Npro98 から進化してきた D&D Works の最新版です。

詳しい紹介: [日本語](https://knlab.nobody.jp/ja/ddw/) / [English](https://knlab.nobody.jp/en/ddw/)

![左に Markdown、右にプレビューを表示した D&D Works 2026 の画面](images/main.png)

## 特長

- **書きながら仕上がりが見える**: 左で書くと、右のプレビューが更新されます。スクロールの位置もそろいます
- **図も数式も文書の中に**: Mermaid の図と TeX の数式を表示します。draw.io の編集画面も同梱し、ネット接続なしで使えます
- **同じ書き方でスライドも**: `---` で区切るとスライドになります。発表者用の画面と PDF 出力もあります
- **HTML と PDF で渡せる**: 画像や図を埋め込んだ 1 つの HTML ファイルか、PDF に出力できます
- **日本語のテキストをきちんと扱う**: Shift_JIS や EUC-JP などを自動で判別し、文字コードと改行を保って保存します

チャットボット用の AIML ファイルも、色分けと折りたたみで読みやすく編集できます。

このリポジトリは配布専用です。ソースコードは含みません。

## ダウンロード

[Releases](https://github.com/knlab/ddw-releases/releases/latest) から `DDW2026-<版>-win-x64.zip` をダウンロードしてください。

1. ZIP を浅いフォルダー（例: `C:\Tools`）に展開します。展開先のパスが長いと失敗することがあります
2. 展開したフォルダーの `DDW.App.exe` を起動します。インストールは不要です

コード署名をしていないため、初回の起動時に Windows の警告が出ることがあります。ZIP の SHA256 を各リリースの説明に載せているので、照合してから使ってください。

## 動作環境

- Windows 10 / 11（64 ビット、x64）。動作確認は Windows 11 で行っています
- .NET のインストールは不要です（同梱しています）
- 展開後の容量は約 330 MB です
- プレビュー・スライド・図・HTML / PDF 出力には WebView2 ランタイムが必要です（Windows 11 と更新済みの Windows 10 には標準で入っています）
- fetch / pull / push などには Git for Windows が必要です

## できないこと

- Windows 専用です。macOS / Linux 版はありません
- スライドのデザインは白い背景の 1 種類です。PowerPoint 形式には出力できません
- AIML は編集だけです。入力の補完や文法の検査はありません
- 自動更新はありません。新しい版は ZIP を入れ替えてください

## 利用条件

KNLab のフリーウェアです。個人・法人・商用を問わず無償で使えます。無断での再配布はできません。詳しくは [LICENSE.txt](LICENSE.txt) を、同梱している第三者ソフトウェアについては [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) をご覧ください（各ライセンスの原文は ZIP の `licenses` フォルダーにあります）。

© 2026 KNLab
