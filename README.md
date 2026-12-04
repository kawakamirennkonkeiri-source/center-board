# センター電子黒板（GitHub Pages で一元管理）

センターの電子黒板・配置図・資材管理アプリを **GitHub Pages** で配信し、
各PCは「ローカルのHTMLファイル」ではなく **URLをブックマーク**して開く。
直したいときは、このリポジトリを1回コミット＆プッシュすれば **全PCは再読込するだけ**で最新になる。

## 公開URL

| 画面 | URL |
|---|---|
| 電子黒板（メイン） | `https://kawakamirennkonkeiri-source.github.io/center-board/` |
| 配置図ツール（単独） | `https://kawakamirennkonkeiri-source.github.io/center-board/haichi.html` |
| 資材管理アプリ | `https://kawakamirennkonkeiri-source.github.io/center-board/shizai.html` |

## 中身

- `index.html` … 電子黒板（メイン画面）
- `haichi.html` … 配置図デジタル配置ツール（電子黒板の中でも使う）
- `shizai.html` … 資材管理アプリ

## 合言葉（2026-12-04〜）

裏の処理（GAS）は**合言葉が合う時だけ**データを返す／保存する。
- 合言葉はApps Scriptの「プロジェクトの設定」→「スクリプト プロパティ」の `CENTER_PASS` に入れる（コードやGitHubには書かない）
- 各PCで電子黒板・資材管理アプリを初めて開くと合言葉を聞かれる。入れた合言葉はそのPCのブラウザにだけ記憶される
  （電子黒板と資材管理アプリで共通。どちらかで1回入れればよい）
- 合言葉を変えたら、各PCで次に開いた時にもう一度聞かれる

## 直し方（更新フロー）

1. このフォルダの `index.html` などを編集
2. `git add <直したファイル> && git commit -m "説明" && git push`
3. 各PCは電子黒板を**再読込（Ctrl+Shift+R）**するだけで最新になる

GASを直したときは、Apps Scriptエディタに貼り替えて「デプロイを管理」→新バージョンでデプロイする（GitHubにはpushしない）。

## ⚠ このリポジトリに入れてはいけないもの

公開リポジトリなので、Excel（シフト・発注書・棚卸）などの個人情報・社内データ・**GASのコード・合言葉・Slackの送り先**は**置かない**。
`.gitignore` で `*.xlsx` 等と `gas/` は除外済み。
