# rails 7.2

## この版の位置づけ

- 対象となる更新パス: Rails 7.2 系を目標候補として評価するとき
- この版を分けた理由: 7.2 系の差分・互換性情報を独立管理し、読み分けしやすくするため

## 破壊的変更 / 移行注意点

- 公式 release notes / upgrade guide で 7.2 の変更点を要確認
- deprecation 解消前提の変更が無いか要確認
- 認証/OIDCフローに影響する defaults / middleware 変更を要確認

## 互換性メモ（Ruby / Rails / 関連gem）

- Ruby: 公式サポート範囲を一次情報で確認する
- Rails: 本ファイルは `7.2` 系のみ対象
- 関連gem: `devise` / `doorkeeper` の 7.2 対応有無を release / CI / issue で確認する

## 調査ポイント（repo / issue / PR / CI / gemspec）

- repo / docs: Rails 7.2 release notes, upgrade guide
- issue / PR: 既知の移行問題、回避策
- CI: 関連gemの 7.2 テスト有無
- gemspec: Rails 要件の上限/下限

## 推奨確認クエリ

- `repo:rails/rails 7.2 release notes`
- `repo:rails/rails 7.2 upgrade guide`
- `repo:heartcombo/devise rails 7.2`
- `repo:doorkeeper-gem/doorkeeper rails 7.2`

## 根拠（一次情報）

- TBD: Rails 7.2 release notes
- TBD: Rails 7.2 upgrade guide

## 未確認項目

- 対象プロジェクトの Ruby バージョン候補との整合性
- 関連gemの正式サポート表明の有無

## 更新日

- 2026-02-23
