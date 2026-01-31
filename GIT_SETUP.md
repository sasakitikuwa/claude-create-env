# Git 準備・初期化手順書

`/commit-commands:commit` や Git 関連のスキルを実行した際に `fatal: not a git repository` というエラーが出た場合の対処手順です。

---

## 1. Git リポジトリの初期化
現在のディレクトリを Git の管理下に置きます。

- **コマンド:**
  ```bash
  git init
  ```
- **何が起きるか:** `.git` という隠しフォルダが作成され、このディレクトリ内で Git コマンドが使えるようになります。

---

## 2. ファイルの追跡開始（ステージング）
コミット（保存）したいファイルを Git の管理対象に追加します。

- **コマンド:**
  ```bash
  git add .
  ```
- **注意:** `.` は「現在のディレクトリのすべてのファイル」を指します。特定のファイルだけを追加したい場合は `git add ファイル名` とします。

---

## 3. コミットスキルの実行
準備ができたら、Claude Code のコミットスキルを呼び出します。

- **コマンド:**
  ```bash
  /commit-commands:commit
  ```
- **何が起きるか:** エージェントが変更内容を分析し、適切なコミットメッセージを自動生成してコミットを完了させます。

---

## 4. (推奨) .gitignore の作成
Git で管理したくないファイル（`node_modules` や環境変数の `.env` など）がある場合は、`.gitignore` ファイルを作成します。

- **例:**
  ```text
  node_modules/
  .env
  .DS_Store
  ```

---

## トラブルシューティング
### エラー: `Author identity unknown`
コミット時に名前やメールアドレスを設定してくださいと言われた場合は、以下を実行します。
```bash
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
```
