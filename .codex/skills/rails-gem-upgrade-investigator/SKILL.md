---
name: rails-gem-upgrade-investigator
description: Railsアプリのgemバージョンアップ調査を行うスキル。`Gemfile` / `Gemfile.lock` から対象gem（例: rails, devise, doorkeeper）を把握し、`rails-gem-upgrade-knowledge-base` の `gems-index.yaml` を入口に gem固有reference を読み分けて、横断サマリ付きの調査結果を作成する。knowledge-base の更新は行わない。このリポジトリ（oidc_op_rp-sample）向けのプロジェクトローカル版。
---

# Rails Gem Upgrade Investigator

`Gemfile` を起点に、対象gemのバージョンアップ調査を行う。

このスキルは「読む側」の実行スキルであり、共有ナレッジ（knowledge-base）の更新は行わない。

## 役割（やること / やらないこと）

### やること

- `Gemfile` / `Gemfile.lock` を読み、対象gemと現状版を把握する。
- `rails-gem-upgrade-knowledge-base` の `references/gems/gems-index.yaml` を入口に、各gemの `index.md` / `common.md` / 版ファイルを読み分ける。
- 必要に応じて `/.codex/upgrade-investigation/*.md` のプロジェクトローカルメモを読む。
- gemごとの調査サマリと、更新順・相互影響の横断サマリを作る。
- `output` に応じて stdout またはファイルに出力する。

### やらないこと

- `rails-gem-upgrade-knowledge-base` の `references/gems/*.md` を作成/更新しない。
- gem reference の構造変更を行わない（必要なら `rails-gem-upgrade-reference-author` を使う）。
- 外部一次情報の最終整理を knowledge-base に反映しない（調査結果として提示のみ）。

## 公開I/F（入力）

以下の入力を自然言語または明示パラメータとして受ける前提で動作する。

- `target_gems`（任意）
- `current_versions`（任意。未指定時は `Gemfile.lock` を優先）
- `target_versions`（任意）
- `output` = `stdout | file`（既定: `stdout`）
- `output_path`（`output=file` 時のみ）
- `include_project_notes` = `true | false`（既定: `true`）

### 解釈ルール

- `target_gems` 未指定時は `Gemfile` から `rails`, `devise`, `doorkeeper` を検出して対象化する。
- 追加gem名が指定された場合は、`gems-index.yaml` に登録されていれば対象に含める。
- 対象gemが検出されない場合は「検出なし」として終了してよい。

## 参照先（読むファイル）

### プロジェクト内

- `Gemfile`
- `Gemfile.lock`（存在時）
- `/.codex/upgrade-investigation/*.md`（存在時、`include_project_notes=true` の場合）

### knowledge-base（共有資産）

- `../rails-gem-upgrade-knowledge-base/references/gems/gems-index.yaml`
- `gems-index.yaml` が指す各gemの `index.md`
- `index.md` が案内する `common.md` / `*_major_minor.md`

## 実行手順

1. `references/investigation-flow.md` を読み、共通調査フローを確認する。
2. `Gemfile` / `Gemfile.lock` を読み、対象gem・現状版を把握する。
3. `target_gems` があれば優先し、無ければ検出結果から対象を決める。
4. `gems-index.yaml` で各gemの入口 (`entrypoint`) を解決する。
5. 各gemの `index.md` を読み、必要な `common.md` / 版ファイルだけ読む。
6. `include_project_notes=true` なら `/.codex/upgrade-investigation/*.md` を追加で読む。
7. gem単位の調査結果をまとめる。
8. `references/cross-gem-checks.md` に従い、更新順・相互影響・同時更新候補を横断整理する。
9. `references/output-format.md` に従って結果を整形し、`stdout` または `file` 出力する。

## Fallback（reference未登録gem）

- `gems-index.yaml` に未登録のgemは `references/fallback-when-reference-missing.md` の手順で最低限調査してよい。
- 再利用価値が高い場合は `rails-gem-upgrade-reference-author` の利用を提案する。
- このスキル自身で knowledge-base を更新してはいけない。

## 出力要件

最低限、以下を含める。

- 対象gem一覧と現状版（取得できた範囲）
- gemごとの調査サマリ
- 横断サマリ（更新順・相互影響・同時更新/後回し候補）
- 追加調査項目（未確認事項）
- 根拠一覧（ローカルファイル + knowledge-base 参照先）

## 依存ルール（重要）

- `rails-gem-upgrade-reference-author` の内部ファイルや手順には依存しない。
- `rails-gem-upgrade-knowledge-base` の共有契約（`contracts/*`, `gems-index.yaml`）にのみ依存する。
- `gems-index.yaml` が読めない場合のみ、規約ベースのフォールバック（`references/gems/<gem>/index.md`）を使う。

## 完了条件

- 対象gemが `Gemfile` / 指定入力から解決されている。
- `gems-index.yaml` を入口に gem reference を読めている（またはフォールバックを使った理由が明示されている）。
- gem単位サマリと横断サマリの両方がある。
- 未確認項目と根拠一覧がある。
- knowledge-base を更新していない。
