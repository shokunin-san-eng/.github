# Contributing Guide

shokunin-san-eng の開発ルールです。参加前に必ず読んでください。

---

## 開発フロー

```
main（本番）← PRマージのみ。直pushは禁止
  └── feature/xxx   ← 作業ブランチ
  └── fix/xxx
  └── hotfix/xxx    ← 緊急対応のみ
```

1. Issueを作成 or 担当Issueを確認
2. `main` から作業ブランチを切る
3. 実装・動作確認
4. PRを作成 → レビュー依頼
5. 承認後マージ（本人マージ可）

---

## ブランチ命名規則

```
feature/issue番号-概要    例: feature/12-add-pdf-export
fix/issue番号-概要        例: fix/34-null-check-estimate
chore/概要                例: chore/update-readme
hotfix/概要               例: hotfix/broken-api-key
```

---

## コミットメッセージ

```
feat: PDF出力機能を追加 (#12)
fix: 見積金額がnullの場合のクラッシュを修正 (#34)
chore: READMEを更新
refactor: 集計ロジックを共通化
```

プレフィックス一覧:
- `feat` 新機能
- `fix` バグ修正
- `chore` ドキュメント・設定・依存更新
- `refactor` 動作変更なしのリファクタリング
- `test` テスト追加・修正

---

## PRのルール

- **1PR = 1目的**（複数の変更を混ぜない）
- タイトルはコミットメッセージと同じ形式
- テンプレートの全項目を埋める
- 動作確認は必ずローカルで行ってからPRを出す
- レビュー承認は最低1名（基本的にみゆ）

---

## 環境構築

```bash
git clone https://github.com/shokunin-san-eng/[リポジトリ名].git
cd [リポジトリ名]
# 各リポジトリのREADMEに従ってください
```

---

## 連絡・質問

- 技術的な質問 → GitHubのIssueにコメント
- 緊急の場合 → Slack `#dev` チャンネル

---

## やってはいけないこと

- `main` への直push
- APIキー・パスワードをコードに直書き（`.env` を使う）
- レビューなしのマージ
- 動作確認なしのPR提出
