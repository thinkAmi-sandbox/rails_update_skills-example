# Planning Flow

`rails-gem-upgrade-reference-refresh-planner` の実行フロー正本。

## 1. 入力確認

- `planning_mode` を確認する（未指定なら `project-current-only`）。
- `target_gems` / `explicit_version_scopes` / `max_jobs` / `include_kb_missing_gems` を確認する。
- `output` / `output_path` を確認する。

## 2. 対象gem検出

- `Gemfile` を読み、direct dependency として `rails`, `devise`, `doorkeeper` を検出する。
- `target_gems` が指定されていれば、その順序を優先する。
- 未検出の gem でも `target_gems` に含まれ、`include_kb_missing_gems=true` なら計画対象として扱ってよい。

## 3. 現状版の取得

- `Gemfile.lock` があれば対象gemの `current_version` を取得する。
- `current_version` から `major.minor` を抽出し `current_version_scope` を作る（詳細は `scope-selection-rules.md`）。
- `Gemfile.lock` が無い / 解決版が無い場合は `unknown` として fallback へ進む。

## 4. KB 状況の確認

- `gems-index.yaml` を読み、登録有無・`entrypoint`・`layout` を確認する。
- 索引が読めない場合のみ `references/gems/<gem>/index.md` の存在確認フォールバックを使う。

## 5. `planned_version_scopes` の決定

- `planning_mode` に従って gem ごとに KB更新対象版を決める。
- planner 内では複数 `planned_version_scopes` を持ってよい。
- `author` に渡す前に単一 `version_scope` ジョブへ分解する。

## 6. `action` の決定（MVP）

- KB未登録 -> `create`
- KB登録済み -> `update`
- `split-versioned` の自動判定は MVP では行わない

## 7. ジョブ分解

- `1ジョブ = 1 gem + 1 action + （必要なら）1 version_scope`
- `version_scope` が複数必要なら複数ジョブに分解する
- `create` は `version_scope` 空の初期作成ジョブを許可する

## 8. 優先度・上限適用

- `priority-rules.md` に従い `P1/P2/P3` を付与する。
- `max_jobs` 指定時は優先度順で先頭から採用する。
- 切り捨てた件数・理由を未確認項目に残す。

## 9. 出力整形

- `author-job-output-format.md` の章立て・表列を使う。
- 根拠はローカルファイル（`Gemfile`, `Gemfile.lock`, `gems-index.yaml` など）に限定する。

## 10. 境界

- KB 更新は行わない。
- 外部一次情報調査は行わない。
- `author` の単数 `version_scope` 契約を破らない。
