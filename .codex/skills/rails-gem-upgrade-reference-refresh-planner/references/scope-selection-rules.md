# Scope Selection Rules

`current_version` から `current_version_scope` を抽出し、`planned_version_scopes` を正規化するルール。

## 用語

- `current_version`: `Gemfile.lock` の解決済みバージョン（例: `6.1.4`）
- `current_version_scope`: `current_version` から抽出した `major.minor`（例: `6.1`）
- `planned_version_scopes`: planner が KB 更新対象として選んだ版ライン群（複数可）
- `version_scope`: `author` に渡す単一ジョブの版ライン（単数）

## 1. `current_version_scope` 抽出

### 基本ルール

- 先頭から数値セグメントを2つ（`major`, `minor`）抽出する。
- `major.minor` 形式の文字列を作る。

### 例

- `6.1.4` -> `6.1`
- `7.2.0` -> `7.2`
- `7.2.0.rc1` -> `7.2`
- `8.0.0.beta1` -> `8.0`

### 抽出不可時

- 数値セグメントを2つ取れない場合は `unknown` とする。
- 未確認項目へ「scope 抽出不可」の理由を記載する。

## 2. `explicit_version_scopes` の正規化

MVPでは入力表現は柔軟だが、内部では `major.minor` 文字列の配列として扱う。

### 期待値（推奨）

- `7.0`
- `7.1`
- `7.2`

### ルール

- 前後の空白を除去する。
- 重複は除去する。
- 不正形式は未確認項目に回し、可能なら有効値のみで継続する。

## 3. `planned_version_scopes` の重複除去・ソート

### 重複除去

- 文字列完全一致で重複除去する。

### ソート

- `major`, `minor` の数値順（昇順）で並べる。
- 数値として解釈できない値は末尾に回す（MVPでは未確認項目へ出す運用を推奨）。

### 例

- 入力: `[7.1, 6.1, 7.0, 7.1]`
- 出力: `[6.1, 7.0, 7.1]`

## 4. `planned_version_scopes` から `author` ジョブへ分解

- planner 内部では複数版ラインを保持してよい。
- `author` 向けには、`version_scope` 単数のジョブへ分解する。
- 1ジョブに複数 `version_scope` を含めない。

## 5. 例（このリポジトリ）

- `Gemfile.lock` の `rails (6.1.4)` -> `current_version_scope=6.1`
- `planning_mode=project-current-only` -> `planned_version_scopes=[6.1]`
- `author` ジョブ -> `rails:update:6.1`
