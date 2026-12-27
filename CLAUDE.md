# writing-dojo

<!--
  Project-specific instructions for Claude Code.
  Common standards (style, Git, Nix) live in ~/.claude/CLAUDE.md (global).
  Keep this file short — only project-specific deltas.
-->

## Purpose

ロジカルライティングの練習と推敲を行う、1ファイルのHTMLアプリ。お題表示・執筆・保存、ルールによる指摘（行番号つき）、NG表現の追加を備える。

## Tech Stack

- HTML + CSS + JavaScript（単一ファイル、CDNなし、外部通信なし）
- 保存: localStorage + JSONの書き出し／読み込み
- 指摘: 正規表現ベースのルール配列。ルールは `/japanese-tech-writing` の規範に基づく
- AIによる丸ごとリライトはしない

## Work Location

- 作業は Orca のワークツリー（ブランチ単位）で行う。main を直接編集しない（方針 B）
- 既存ワークツリー: `loach/`（ブランチ `RyotaOnoe/writing-dojo-mvp`）
- ブランチ名・コミット形式は `~/.claude/rules/git.md` に従う
- PR は、作業が完了して実装が確認できた時点で作る。merge はオーナーが指示したときだけ行う

## Common Commands

```bash
# Run: app/index.html をブラウザで開く（ビルド不要）
open app/index.html

# Test: 手動確認（自動テストはMVP対象外）
```

## Project-Specific Notes

- 成果物は `app/index.html` の1ファイル。外部依存を入れない
- 業務データは入れない（会社PCでも使えるようにするため）
- JSONの書き出し先は `exports/`（Gitで追跡しない。`.gitignore` に追加する）。Vault（Officer）には書かない
- 要件定義書は `docs/requirements.md` に置く（Vaultの `01_PROJECT/` には作らない）
- 優先順位: writing-dojo → infra-lab
- 後回し: 逆アウトライン、diff、お手本ライブラリ、悪癖ランキング
