# Fallback When Reference Is Missing

`gems-index.yaml` に未登録のgemを調査する最低限の手順。

## 目的

調査を止めずに進めるための暫定フロー。knowledge-base を更新する手順ではない。

## 手順

1. `Gemfile` / `Gemfile.lock` から gem 名と現状版を確認する。
2. ローカルコードから利用箇所（initializer, routes, middleware, model/controller 呼び出し）を検索する。
3. 外部一次情報を確認する（README/CHANGELOG/releases/gemspec/CI）。
4. 調査結果に「knowledge-base 未登録のため暫定調査」と明記する。
5. 再利用価値が高ければ `rails-gem-upgrade-reference-author` で登録提案する。

## 再利用価値が高いとみなす目安

- 複数プロジェクトで使われる可能性が高い。
- 破壊的変更が多い/追跡コストが高い。
- 認証・認可・決済など影響範囲が広い。

## 禁止事項

- 暫定調査の内容を knowledge-base に直接書き込まない。
- 根拠不明の推測を断定しない。
