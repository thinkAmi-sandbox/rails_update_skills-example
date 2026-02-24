# Priority Rules

`rails-gem-upgrade-reference-refresh-planner` のジョブ優先度付けルール（MVP）。

## 優先度定義

### `P1`

- `Gemfile.lock` の `current_version_scope` 由来のジョブ
- 実プロジェクトで現在使っている版ラインをKB更新対象にするジョブ

### `P2`

- `explicit_version_scopes` 由来のジョブ
- 次期候補版や手動で指定した版ラインのジョブ

### `P3`

- `kb-existing-lines` 等で KB 側から拾った補完ジョブ
- 現在版/明示指定より優先度を下げる定期メンテ枠

## 同一優先度内の並び順

1. `gem` 昇順
2. `version_scope` 数値順（`major.minor`）
3. `action`（`create` -> `update` -> `split-versioned`）

## `max_jobs` の扱い

- `max_jobs` 未指定時は全件出力する。
- 指定時は優先度順・並び順で先頭から採用する。
- 切り捨てたジョブ件数と対象を `未確認項目 / 追加判断が必要な点` に記載する。

## 例

- `P1`: `rails:update:6.1`
- `P2`: `rails:update:7.0`, `rails:update:7.1`
- `P3`: `rails:update:7.2`（KB定期メンテ対象として）

## 境界

- 優先度は `author` 実行順の提案であり、最終実行判断は人間または外側の runner に委ねる。
