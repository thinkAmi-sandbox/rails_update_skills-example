# Planning Modes

`planning_mode` ごとの `planned_version_scopes` 決定ルール。

## 共通ルール

- planner 内では `planned_version_scopes` を複数持ってよい。
- `author` 実行ジョブへ変換するときは、必ず単一 `version_scope` に分解する。
- `version_scope` は KB更新対象版（通常 `major.minor`）を表す。

## 1. `project-current-only`（既定）

### 目的

- 現在使っている版ラインの KB をまず更新する。

### ルール

- `Gemfile.lock` の `current_version` から `current_version_scope` を抽出する。
- `current_version_scope` が有効なら `planned_version_scopes=[current_version_scope]`。
- 抽出できない場合は `planned_version_scopes=[]` とし、未確認項目に理由を記載する。

### 典型例

- `rails 6.1.4` -> `planned_version_scopes=[6.1]`

## 2. `project-current-plus-explicit`

### 目的

- 現在版ラインに加えて、調査したい将来版ラインを KB 更新対象に含める。

### ルール

- `project-current-only` の結果に `explicit_version_scopes` を加算する。
- 重複は除去する。
- ソートは数値順（`major`, `minor`）昇順。
- `explicit_version_scopes` 未指定なら `project-current-only` と同じ扱い。

### 典型例

- `current_version_scope=6.1`, `explicit_version_scopes=[7.0, 7.1]`
- `planned_version_scopes=[6.1, 7.0, 7.1]`

## 3. `explicit-only`

### 目的

- `Gemfile.lock` 現状版に引っ張られず、KB更新対象を明示指定で決める。

### ルール

- `explicit_version_scopes` のみを採用する。
- `Gemfile.lock` は `current_version` 記録や優先度参考には使ってよい。
- `explicit_version_scopes` 未指定ならジョブ生成なしとし、入力不足を未確認項目に記載する。

### 典型例

- `explicit_version_scopes=[7.2]` -> `planned_version_scopes=[7.2]`

## 4. `kb-existing-lines`

### 目的

- KB に既にある版ラインを定期的にリフレッシュする。

### ルール

- `references/gems/<gem>/<gem>_<major>_<minor>.md` のファイル名から版ラインを抽出する。
- 版ファイルが無い場合は `planned_version_scopes=[]`（必要なら `index/common` 更新ジョブを別途出す）。
- `Gemfile.lock` の `current_version` は優先度や理由づけの補助に使う。

### 典型例

- `rails/rails_7_0.md`, `rails_7_1.md`, `rails_7_2.md` がある
- `planned_version_scopes=[7.0, 7.1, 7.2]`

## モード選択の目安

- 普段のMVP運用: `project-current-only`
- 現在版 + 次期候補の仕込み: `project-current-plus-explicit`
- 定期KBメンテ（既存版ライン全更新）: `kb-existing-lines`
- 明示的な版ラインだけ更新: `explicit-only`
