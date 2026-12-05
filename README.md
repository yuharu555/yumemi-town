# ゆめみ町 設定サイト

`index.html` と `map.webp` を置いただけの静的サイトです。

## GitHub Pages で公開する手順

1. GitHub で新しいリポジトリを作る（例：`yumemi-town`）。Public にする。
2. このフォルダの中身（`index.html` と `map.webp`）をリポジトリにアップロードする。
   - Web画面なら：リポジトリのページで「Add file → Upload files」で2つのファイルをドラッグ。
   - git なら：`git add . && git commit -m "yumemi town site" && git push`
3. リポジトリの「Settings → Pages」を開く。
4. 「Build and deployment」の Source を「Deploy from a branch」にし、Branch を `main` / フォルダを `/ (root)` にして Save。
5. 数分待つと、Pages の画面に公開URLが出る。
   - URLの形：`https://<ユーザー名>.github.io/<リポジトリ名>/`

## 更新のしかた

設定が変わったら `index.html` を直して、同じ手順でアップロード（push）し直すだけです。自動で再公開されます。
