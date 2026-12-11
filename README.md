# GitBucket HTML Preview

GitBucket 4.35.0 のリポジトリと Issue で、`.html`・`.htm` ファイルを画面内でプレビューできるプラグインです。

## ダウンロード

[HTML Preview 1.0.0 の JAR をダウンロード](https://github.com/kazuharu2022/HTML_Preview4Gitbucket/raw/refs/heads/main/gitbucket-html-preview-plugin-gitbucket_4.35.0-1.0.0.jar)

## GitBucket 4.35.0 にインストール

1. ダウンロードした JAR を、GitBucket サーバーの `$GITBUCKET_HOME/plugins/` に配置します。データディレクトリが既定のままなら `~/.gitbucket/plugins/` です。Docker で運用している場合は、コンテナが使用する GitBucket のデータボリューム内の `plugins/` に配置します。
2. GitBucket を再起動します。
3. 管理画面の **Plugins** に **HTML Preview** とバージョン **1.0.0** が表示されることを確認します。

## リポジトリ画面での使い方

1. リポジトリで `.html` または `.htm` ファイルを開きます。
2. **Raw** の隣にある **HTML プレビュー** を押すと、ソース表示がプレビューに切り替わります。
3. **ソースを表示** を押すと、元のソース表示に戻ります。

**ソース表示**

![リポジトリで HTML ソースを表示し、HTML プレビューボタンが見えている画面](./%E3%82%BD%E3%83%BC%E3%82%B9%E8%A1%A8%E7%A4%BA.png)

**プレビュー表示**

![同じ HTML をプレビューし、ソースを表示ボタンが見えている画面](./preview%E8%A1%A8%E7%A4%BA.png)

## Issue 画面での使い方

1. Issue の本文またはコメントに `.html`・`.htm` ファイルを添付して保存します。同じ GitBucket 内の HTML ファイルへのリンクも使えます。
2. 添付ファイルやリンクの隣にある **HTML プレビュー** を押すと、Issue の中にファイルの内容が表示されます。
3. **プレビューを閉じる** を押すと、表示を折りたためます。

## プレビューの仕様

- UTF-8 の HTML ファイルに対応し、上限は 2 MiB です。
- HTML を取得できる範囲には、GitBucket の既存のアクセス権限が適用されます。
- インライン CSS と `data:` 形式の画像を表示できます。JavaScript の実行、フォーム送信、リンクの遷移、別ファイルの CSS や画像の読み込みは無効です。
