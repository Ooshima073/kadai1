# 新潟グルメ＆お出かけ紹介サイト（課題1）

新潟のおすすめグルメを紹介するミニサイトです。

## 使った主なGitコマンド

- `git switch -c ブランチ名`：作業用ブランチを作成して切り替える
- `git add` / `git commit`：変更をステージして履歴に記録する
- `git merge ブランチ名`：別ブランチの変更を取り込む
- `git status` / `git log --oneline --graph --all`：作業状態と履歴を確認する
- `git check-ignore -v myfile.md`：ignoreルールが適用されるか確認する
- `git tag -a v1.0 -m "完成版 v1.0"`：完成版にタグを付ける
- `git push origin main feature/color feature/list-styles`：ブランチをGitHubへ送る
- `git push origin v1.0`：タグをGitHubへ送る

## 学んだこと

- 作業内容ごとにブランチを分けると、変更を整理してから `main` に統合できる。
- 同じ行を別々のブランチで変更するとコンフリクトが起きる。競合箇所を確認して残す内容を選び、マーカーを削除してから `add` と `commit` を行う。
- `.gitignore` は未追跡ファイルを管理対象外にする設定で、すでに追跡中のファイルには別途対応が必要。
- タグをpushすると、GitHub上でも特定の完成版を確認できる。
