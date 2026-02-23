---
name: rails-gem-upgrade-reference-author
description: Rails系gemのアップグレード調査用 reference（`rails-gem-upgrade-knowledge-base/references/gems/*`）を追加/更新するスキル。`gems-index.yaml` と `contracts/*` を読み、`templates/*` 経由で `index.md` / `common.md` / `*_major_minor.md` を作成・更新する。自由記述で直接構造を崩さない。このリポジトリ（oidc_op_rp-sample）向けのプロジェクトローカル版。
---

# Rails Gem Upgrade Reference Author

共有knowledge-baseの gem reference を保守する「書く側」のスキル。

`rails-gem-upgrade-investigator` の内部実装には依存せず、`rails-gem-upgrade-knowledge-base` の契約とテンプレートに従って更新する。

## 役割（やること / やらないこと）

### やること

- 新しいgemの reference ディレクトリを追加する（`index.md`, `common.md`）。
- 既存gemの `index.md` / `common.md` を更新する。
- 破壊的変更や情報増加に応じて `*_major_minor.md` を追加する。
- `gems-index.yaml` を更新する（既定: 更新する）。
- 契約（`contracts/*`）とテンプレート（`templates/*`）に従って、構造を維持する。

### やらないこと

- `rails-gem-upgrade-investigator` の `SKILL.md` や `references/` を更新しない。
- gemバージョンアップの実装（Gemfile編集/lock更新）をしない。
- 自由記述で `gems/<gem>/*.md` をゼロから作らない（テンプレート経由必須）。

## 公開I/F（入力）

- `gem`（必須）
- `action` = `create | update | split-versioned`（既定: `create`）
- `version_scope`（任意。例: `7.2`）
- `reason`（任意。例: `breaking changes`, `file too large`, `new release`）
- `sources`（任意。事前に与えられたURL/メモ）
- `update_index` = `true | false`（既定: `true`）

## Template-driven ポリシー（重要）

`gems/<gem>/...md` を自由記述で直接作成・更新しない。必ず以下を使う。

- `rails-gem-upgrade-knowledge-base/references/templates/gem-index-template.md`
- `rails-gem-upgrade-knowledge-base/references/templates/gem-version-template.md`
- `rails-gem-upgrade-knowledge-base/references/contracts/*`

不明な項目は `TBD` / `要確認` / `該当なし` として残してよい。必須見出しを消さないことを優先する。

## 実行手順

1. `references/authoring-workflow.md` を読む。
2. `rails-gem-upgrade-knowledge-base/references/contracts/*` を読み、フォーマット契約を確認する。
3. `gems-index.yaml` を読み、対象gemの登録状況と `entrypoint` を確認する。
4. `action` に応じて、作成/更新対象ファイルを決める。
5. 一次情報を調査する（`references/source-priority.md` 参照）。
6. テンプレートをコピーして下書きを作る（テンプレート経由）。
7. 契約に従って内容を記入し、`index.md` の読み順・版ファイル一覧・判断基準を更新する。
8. `update_index=true` の場合は `gems-index.yaml` を更新する。
9. `references/quality-checklist.md` でセルフチェックする。
10. 変更内容サマリ・根拠・未確認項目を出力する。

## `action` の意味

- `create`
  - 新規gemのディレクトリ作成（`index.md`, `common.md`）を行う。
  - 必要なら最初の版ファイルも追加する。
- `update`
  - 既存の `index.md` / `common.md` / 版ファイルを更新する。
- `split-versioned`
  - 情報が増えた既存gemに版ファイル構造を導入/整理する。
  - `index.md` の入口契約を維持する。

## 出力要件

最低限、以下を含める。

- 追加/更新対象ファイル一覧
- 変更内容サマリ（どの情報をどこへ記録したか）
- 根拠一覧（一次情報中心）
- 未確認項目
- `investigator` 利用時の確認ポイント（どのファイルを読む想定か）

## 依存ルール（重要）

- `rails-gem-upgrade-investigator` の内部仕様に依存しない。
- 共有契約は `rails-gem-upgrade-knowledge-base` の `contracts/*` と `gems-index.yaml` のみ。
- 契約を変更する場合は、先に `contracts/*` を更新してから reference を更新する。

## 完了条件

- `gems-index.yaml` と gem配下のファイル構成が整合している。
- `index.md` / 版ファイルが契約の必須見出しを満たしている。
- 根拠と未確認項目が記載されている。
- テンプレート経由で構造を維持している。
