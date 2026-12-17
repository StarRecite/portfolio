# 對田暖人 | Game Programmer Portfolio

## 公開
Settings → Pages → Build and deployment → Source: Deploy from a branch → main / (root) → Save.
公開予定: https://starrecite.github.io/portfolio/
編集画面: https://starrecite.github.io/portfolio/admin.html

## 編集方法
- 編集画面で基本情報、作品、解説、掲載順、配色、リンク、画像を変更できます。プレビューで確認してください。
- JSONをダウンロードし、GitHubの data/portfolio.json を手動で更新する方法もあります。
- 直接保存する場合は GitHub Settings → Developer settings → Personal access tokens → Fine-grained tokens で portfolio のみに Contents: Read and write を付与した期限付きトークンを作成し、編集画面に入力します。トークンを共有したり、ファイルに保存したりしないでください。保存後は入力欄が消去されます。
- 保存内容は公開リポジトリにコミットされます。個人情報・非公開資料・秘密情報を入れないでください。過去のコミットにも残る場合があります。
- 小さい画像（1MB以内）は編集画面で選択可能です。大量の画像や動画はリポジトリの assets や外部の公開リンクを使用してください。動画・ZIPはリンク登録方式です。
- JSONの変更が公開サイトに反映されるには GitHub Pages のビルドが必要です。
- 管理画面自体は公開されていますが、GitHubへの書き込みには権限のあるトークンが必要です。

## ファイル
- index.html: トップページ
- works.html: 作品詳細（idパラメータ）
- admin.html: 編集画面
- data/portfolio.json: 掲載内容
- css/style.css: デザイン
- js/site.js / js/admin.js: 表示・編集処理

初期文章は確認用の下書きです。実測値・正式名称・動画・画像・資料の公開許可を確認してから掲載してください。
