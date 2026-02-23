# rails 7.1

## この版の位置づけ

- 対象となる更新パス: Rails 7.0 系から 7.1 系、または中継候補として 7.1 系を評価するとき
- この版を分けた理由: 7.0 からの差分と移行観点を独立して管理するため

## 破壊的変更 / 移行注意点

- 公式 release notes / upgrade guide で 7.0 -> 7.1 の差分を要確認
- default 設定や framework behavior の変更点を要確認
- `devise` / `doorkeeper` 周辺の互換性情報（CI / issue / release）を要確認

## 互換性メモ（Ruby / Rails / 関連gem）

- Ruby: 公式サポート範囲を一次情報で確認する
- Rails: 本ファイルは `7.1` 系のみ対象
- 関連gem: 認証/OIDC系 gem の 7.1 対応状況を個別に確認する

## 調査ポイント（repo / issue / PR / CI / gemspec）

- repo / docs: Rails 7.1 release notes, upgrade guide
- issue / PR: 移行時の既知問題や回避策
- CI: 関連gemの 7.1 を含む matrix の有無
- gemspec: rails / activerecord 依存要件

## 推奨確認クエリ

- `repo:rails/rails 7.1 release notes`
- `repo:rails/rails 7.1 upgrade guide`
- `repo:heartcombo/devise rails 7.1`
- `repo:doorkeeper-gem/doorkeeper rails 7.1`

## 根拠（一次情報）

- TBD: Rails 7.1 release notes
- TBD: Rails 7.1 upgrade guide

## 未確認項目

- このプロジェクトで使っている middleware / initializer への具体影響

## 更新日

- 2026-02-23
