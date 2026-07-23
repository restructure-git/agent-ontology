# CHANGELOG_AI.md — AIによる変更履歴

人間のCHANGELOGとは別に、AIエージェントが行った変更を記録する。デバッグ時やレビュー時に「いつ・どのAIが・なぜ・何を変えたか」を追跡できるようにするのが目的。

## 書き方

変更を行うたびに、一番上に新しいエントリを追記する（新しいものが上）。

```markdown
## [YYYY-MM-DD] 変更タイトル
- **AI**: Claude Code / ChatGPT / Codex 等
- **タスク**: 対応したIssue/依頼の概要
- **変更内容**: 何を変えたか（箇条書き）
- **理由**: なぜその変更が必要だったか
- **影響ファイル**: `path/to/file`
```

---

## [2026-07-23] リポジトリ初期scaffold作成
- **AI**: Claude Code
- **タスク**: agent-ontologyリポジトリの雛形一式を作成（ai-project-templateの構成・思想を継承）
- **変更内容**:
  - ルートに `README.md` / `LICENSE` / `.gitignore` / `CLAUDE.md` / `AGENTS.md` を作成
  - `.ai/` 以下に運用ドキュメント一式を作成（内容は理論書プロジェクト向けに適応）
  - `docs/` に三層構造（Ontology/Theory/Engineering）+ Glossary + Open Questions + References の雛形を作成
  - `examples/` `assets/` を作成し、理論本文と具体例を分離する構造を用意
- **理由**: 「Agent」概念をOntology → Theory → Engineeringの三層で整理する理論書としての土台を用意するため
- **影響ファイル**: `.ai/*`, `README.md`, `LICENSE`, `.gitignore`, `CLAUDE.md`, `AGENTS.md`, `docs/*`, `examples/*`, `assets/*`
