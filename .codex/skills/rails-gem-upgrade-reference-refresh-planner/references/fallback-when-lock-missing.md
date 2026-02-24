# Fallback When `Gemfile.lock` Is Missing

`Gemfile.lock` が無い/読めない場合でも planner を止めないための暫定フロー。

## 目的

- KB更新計画を完全停止せず、最低限のジョブ候補を出す。
- ただし `current_version` 由来の判断ができないことを明示する。

## 手順

1. `Gemfile` を読み、対象gem候補を検出する。
2. `current_version` / `current_version_scope` は `unknown` とする。
3. `gems-index.yaml` を読み、KB登録状況を確認する。
4. `planning_mode` に応じて以下の扱いをする。

## `planning_mode` ごとの fallback

### `project-current-only`

- `current_version_scope` が決められないため、`planned_version_scopes=[]`
- 未確認項目に「`Gemfile.lock` 不在のため current version line を決定できない」と記載する
- 必要なら `update`（`version_scope` 空、`index/common` 更新中心）を提案してよい

### `project-current-plus-explicit`

- `current_version_scope` 部分は未確定として扱う
- `explicit_version_scopes` があれば、その分だけジョブ生成してよい

### `explicit-only`

- `explicit_version_scopes` があれば通常どおりジョブ生成してよい
- MVPの lock 不在時はこのモードが最も安定

### `kb-existing-lines`

- KB 既存版ラインからジョブ生成してよい
- `current_version` 由来の優先度付けはできないため、理由にその旨を記載する

## 出力時の注意

- `current_version=unknown`, `current_version_scope=unknown` を明示する
- 未確認項目に `Gemfile.lock` 不在の影響を記載する
- KB更新や外部調査は行わない

## 推奨

- `Gemfile.lock` が無い状態では、`explicit-only` または `kb-existing-lines` を検討する
- `project-current-*` 系は lock 不在時に判断不足が増える
