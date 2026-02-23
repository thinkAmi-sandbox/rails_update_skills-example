---
name: rails-gem-upgrade-knowledge-base
description: Rails系gemのバージョンアップ調査で共有するナレッジベース。`references/gems/gems-index.yaml` を入口に、gemごとの `index.md` / `common.md` / 版ファイルを保持し、`contracts/*` と `templates/*` でフォーマット契約を定義する。`rails-gem-upgrade-investigator` と `rails-gem-upgrade-reference-author` の共有資産として使う。このリポジトリ（oidc_op_rp-sample）向けのプロジェクトローカル版。
---

# Rails Gem Upgrade Knowledge Base

`rails-gem-upgrade-investigator` と `rails-gem-upgrade-reference-author` が共有する資産置き場。

このスキルは原則としてロジックを持たない。役割は以下に限定する。

- gem reference の入口 (`references/gems/gems-index.yaml`)
- フォーマット契約 (`references/contracts/*`)
- テンプレート (`references/templates/*`)
- gem固有のreference (`references/gems/<gem>/...`)

## 使い方（読む側 / 書く側）

### investigator（読む側）

- まず `references/gems/gems-index.yaml` を読む。
- `gems.<gem>.entrypoint` が指す `index.md` を読む。
- `index.md` の案内に従って `common.md` / 版ファイルを必要分だけ読む。

### reference-author（書く側）

- 先に `references/contracts/*` を読む。
- `references/templates/*` を使って下書きを作る（テンプレート経由）。
- `references/gems/gems-index.yaml` と `references/gems/<gem>/...` を整合させる。

## ディレクトリ契約（固定）

- 各gemは最初からディレクトリ構成に統一する。
- 入口は必ず `index.md`。
- 共通詳細は `common.md`（必要時）。
- 版差分は `<gem>_<major>_<minor>.md`。
- patch単位分割は原則禁止（必要時のみ例外）。

## 参照順

1. `references/contracts/*`（契約）
2. `references/templates/*`（テンプレート）
3. `references/gems/gems-index.yaml`（入口解決）
4. `references/gems/<gem>/index.md`（gem入口）
5. `references/gems/<gem>/common.md` / `*_major_minor.md`（詳細）

## 注意

- gem固有の詳細手順や運用ロジックは他スキル (`investigator` / `reference-author`) 側に置く。
- このスキルの `SKILL.md` は薄く保ち、詳細は `references/` に置く。
