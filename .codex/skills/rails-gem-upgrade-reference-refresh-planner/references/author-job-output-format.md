# Author Job Output Format

`rails-gem-upgrade-reference-refresh-planner` が出力する `rails-gem-upgrade-reference-author` 向けジョブ一覧の公開I/F契約。

## 章立て（固定推奨）

1. `調査前提（入力と検出結果）`
2. `対象gemの現状サマリ`
3. `KB更新対象計画（gem別）`
4. `author 実行ジョブ一覧（単一 version_scope）`
5. `未確認項目 / 追加判断が必要な点`
6. `根拠ファイル一覧`

## `対象gemの現状サマリ` の最小列

| 列 | 説明 |
| --- | --- |
| `gem` | gem名 |
| `declared_in_gemfile` | `Gemfile` に direct dependency としてあるか |
| `current_version` | `Gemfile.lock` の解決済み版（無ければ `unknown`） |
| `current_version_scope` | `major.minor` 抽出結果（無ければ `unknown`） |
| `kb_registered` | `gems-index.yaml` に登録済みか |
| `kb_layout` | `versioned` / `single` / `unknown` |
| `notes` | 補足 |

## `KB更新対象計画（gem別）` の最小列

| 列 | 説明 |
| --- | --- |
| `gem` | gem名 |
| `planning_mode` | 適用モード |
| `planned_version_scopes` | planner 内で選んだ版ライン群 |
| `proposed_actions` | 予定アクションの要約（例: `update x 3`） |
| `reason` | 選定理由 |
| `priority_hint` | 優先度の概要 |

## `author 実行ジョブ一覧` の固定列

| 列 | 説明 |
| --- | --- |
| `job_id` | ジョブ識別子 |
| `priority` | `P1` / `P2` / `P3` |
| `gem` | gem名 |
| `action` | `create` / `update` / `split-versioned` |
| `version_scope` | 単一のKB更新対象版（不要なら空） |
| `reason` | このジョブを作る理由 |
| `source_of_decision` | 決定根拠（`Gemfile.lock`, `explicit_input` など） |
| `depends_on_jobs` | 依存ジョブ（MVPでは空欄可） |
| `notes` | 補足 |

## `job_id` 規則

- 形式: `<gem>:<action>:<version_scope-or-none>`
- 例:
  - `rails:update:6.1`
  - `devise:create:none`

## `source_of_decision` の許容値（MVP）

- `Gemfile.lock`
- `Gemfile`
- `gems-index.yaml`
- `explicit_input`
- `kb_filesystem_fallback`
- `mixed`

## 重要ルール

- `author` ジョブは必ず単一 `version_scope` 単位に分解する。
- `version_scope` を複数値で1行に書かない。
- KB更新や外部調査の実行結果はここに書かない（planner の出力に限定）。

## 例（このリポジトリ）

前提: `Gemfile.lock` に `rails (6.1.4)`、`planning_mode=project-current-only`

```md
## author 実行ジョブ一覧（単一 version_scope）

| job_id | priority | gem | action | version_scope | reason | source_of_decision | depends_on_jobs | notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `rails:update:6.1` | `P1` | `rails` | `update` | `6.1` | current version line をKB更新対象にする | `Gemfile.lock` |  | current_version=`6.1.4` |
```
