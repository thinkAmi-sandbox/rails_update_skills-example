---
name: rails-gem-upgrade-reference-refresh-planner
description: Rails系gemのアップグレード調査用 knowledge-base を更新するための refresh 計画スキル。単一リポジトリの `Gemfile` / `Gemfile.lock` と `rails-gem-upgrade-knowledge-base` の `gems-index.yaml` を読み、`rails-gem-upgrade-reference-author` に渡す更新ジョブ（`1 gem + 1 action + 1 version_scope`）を計画する。knowledge-base の更新や外部一次情報調査は行わない。このリポジトリ（oidc_op_rp-sample）向けのプロジェクトローカル版。
---

# Rails Gem Upgrade Reference Refresh Planner

`rails-gem-upgrade-reference-author` に渡す KB 更新ジョブを計画する。

このスキルは「何を更新するか」を決める planner であり、KB 更新そのものは行わない。

## 役割（やること / やらないこと）

### やること

- `Gemfile` / `Gemfile.lock` を読み、対象gemと現状版（`current_version`）を把握する。
- `rails-gem-upgrade-knowledge-base` の `gems-index.yaml` を読み、KB登録状況を確認する。
- `planning_mode` に従い、KB更新対象版（`planned_version_scopes`）を決める。
- `rails-gem-upgrade-reference-author` 向けに、単一 `version_scope` のジョブへ分解する。
- 優先度・理由・未確認項目・根拠ファイル一覧を出力する。

### やらないこと

- `rails-gem-upgrade-knowledge-base` の `references/gems/*` を更新しない。
- 外部一次情報（repo / releases / changelog / gemspec / CI）を調査しない。
- `rails-gem-upgrade-reference-author` を自動実行しない（runner は別責務）。
- `Gemfile` / `Gemfile.lock` を更新しない。
- `rails-gem-upgrade-reference-author` の単数 `version_scope` 契約を崩さない。

## 位置づけ（他スキルとの関係）

- `rails-gem-upgrade-reference-refresh-planner`
  - `what to refresh` を決める（本スキル）
- `rails-gem-upgrade-reference-author`
  - `how to write/update KB` を実行する（書く側ワーカー）
- `rails-gem-upgrade-investigator`
  - KB を使ってプロジェクト向け調査サマリを作る（読む側）

## 公開I/F（入力）

- `target_gems`（任意）
- `planning_mode`（任意。既定: `project-current-only`）
- `explicit_version_scopes`（任意。複数可。`planning_mode` により使用）
- `output` = `stdout | file`（既定: `stdout`）
- `output_path`（`output=file` のとき任意）
- `max_jobs`（任意）
- `include_kb_missing_gems` = `true | false`（既定: `true`）

### 入力の解釈（重要）

- `target_gems` 未指定時は `Gemfile` から `rails`, `devise`, `doorkeeper` を検出して対象化する。
- `explicit_version_scopes` は planner 内でのみ複数可とする。`author` に渡す前に単一 `version_scope` ジョブへ分解する。
- `version_scope` は KB更新対象版（例: `7.2`）であり、`Gemfile.lock` の `current_version` とは別概念。
- `output=file` かつ `output_path` 未指定時は、MVPでは自動ファイル生成せず、保存先提案を出しつつ stdout 返却として扱ってよい。

## `planning_mode`（MVP）

- `project-current-only`（既定）
  - `Gemfile.lock` の現状版から `major.minor` を抽出して、その版ラインのみ計画する。
- `project-current-plus-explicit`
  - 現状版ラインに加えて、明示指定した `explicit_version_scopes` を追加する。
- `explicit-only`
  - `explicit_version_scopes` のみを使う。`Gemfile.lock` は補助情報として読む。
- `kb-existing-lines`
  - KB の既存版ファイル（`*_major_minor.md`）から版ラインを抽出して計画する。

詳細ルールは `references/planning-modes.md` を参照する。

## 出力要件（公開I/F）

以下の章立てで出力する（固定推奨）。

1. `調査前提（入力と検出結果）`
2. `対象gemの現状サマリ`
3. `KB更新対象計画（gem別）`
4. `author 実行ジョブ一覧（単一 version_scope）`
5. `未確認項目 / 追加判断が必要な点`
6. `根拠ファイル一覧`

`author` 実行ジョブ一覧は、必ず `1ジョブ = 1 gem + 1 action + （必要なら）1 version_scope` に分解する。

詳細な列定義は `references/author-job-output-format.md` を参照する。

## 参照先（読むファイル）

### プロジェクト内

- `Gemfile`
- `Gemfile.lock`（存在時）

### knowledge-base（共有資産）

- `../rails-gem-upgrade-knowledge-base/references/gems/gems-index.yaml`
- 必要時: `references/gems/<gem>/index.md`（存在確認/入口確認）
- 必要時: `references/gems/<gem>/*.md`（版ファイル名の一覧確認）

### 連携先スキル（仕様確認）

- `../rails-gem-upgrade-reference-author/SKILL.md`（単数 `version_scope` 契約の確認用）

## 実行手順

1. `references/planning-flow.md` を読む。
2. 入力を確認する（`planning_mode`, `target_gems`, `explicit_version_scopes`, `max_jobs`）。
3. `Gemfile` を読み、対象gem候補を検出する。
4. `Gemfile.lock` があれば現状版 (`current_version`) を取得し、`current_version_scope` を抽出する。
5. `gems-index.yaml` を読み、KB登録状況・`entrypoint`・`layout` を確認する。
6. `planning_mode` に従って `planned_version_scopes` を決める。
7. `action`（MVPでは `create` / `update` 中心）を決める。
8. `rails-gem-upgrade-reference-author` 向けに単一 `version_scope` ジョブへ分解する。
9. `references/priority-rules.md` に従って優先度・並び順を決める。
10. `max_jobs` があれば上限適用し、切り捨て分を未確認項目へ記載する。
11. `references/author-job-output-format.md` に従って出力を整形する。
12. `output` に応じて stdout 返却またはファイル出力を行う。

## Fallback（`Gemfile.lock` なし / KB索引不整合）

- `Gemfile.lock` が無い場合は `references/fallback-when-lock-missing.md` の手順を使う。
- `gems-index.yaml` が読めない場合は、`references/gems/<gem>/index.md` の存在確認フォールバックを使って計画を継続してよい。
- いずれも KB 更新は行わない。

## 例（このリポジトリのMVP想定）

- 前提:
  - `Gemfile.lock` に `rails (6.1.4)` がある
  - `planning_mode=project-current-only`
- 計画例:
  - `current_version=6.1.4`
  - `current_version_scope=6.1`
  - `author` ジョブ: `rails:update:6.1`（`version_scope=6.1`, `priority=P1`）

## 完了条件

- 対象gemと `current_version` / `current_version_scope` が取得できた範囲で明示されている。
- KB登録状況（`gems-index.yaml` 基準）が確認されている。
- `planned_version_scopes` が `planning_mode` に従って決まっている。
- `author` 実行ジョブ一覧が単一 `version_scope` 単位に分解されている。
- 優先度・理由・未確認項目・根拠ファイル一覧がある。
- KB更新や外部一次情報調査を行っていない。
