# CLAUDE.md — AIエージェント運用指示書

## この文書の役割

このファイルは、Claude Code・ChatGPT・Codex など、このリポジトリで作業する **すべてのAIエージェントに向けた「最初に読むべき指示書」** です。

このリポジトリは `ai-project-template` の構成・運用ルールを継承していますが、**アプリケーションコードを持たない「理論書」リポジトリ**である点が最大の違いです。目的は「Agent」という概念を存在論（Ontology）→ 理論（Theory）→ 工学（Engineering）の三層で整理し、思考の履歴を残しながら理論を積み上げていくことです。理論を早く完成させることより、議論の変遷を残すことを優先します。

## 作業を始める前に読む順序

1. [`PRINCIPLES.md`](PRINCIPLES.md) — このリポジトリ固有の執筆原則を理解する
2. [`PROJECT_STATE.md`](PROJECT_STATE.md) — 現在の状況・進行中の議論・既知の未解決点を確認する
3. [`DECISIONS.md`](DECISIONS.md) — 過去の重要な意思決定を確認する（同じ議論を繰り返さない）
4. [`ARCHITECTURE.md`](ARCHITECTURE.md) — 三層構造とdocs構成を把握する
5. [`GLOSSARY.md`](GLOSSARY.md) — 運用上の用語（理論用語は [`../docs/04-glossary.md`](../docs/04-glossary.md)）を確認する
6. [`CODING_RULES.md`](CODING_RULES.md) — 執筆規約を確認する

これをチェックリストとして実行可能な形にしたものが [`SESSION_START.md`](SESSION_START.md) です。作業開始時は基本的にこちらを使う。

## タスクに取り組むとき

- 新しいタスクは [`TASK_TEMPLATE.md`](TASK_TEMPLATE.md) の形式に沿って整理する
- 実装方針ならぬ「記述方針」に選択肢がある場合、独断で進めず、影響が大きい場合はユーザーに確認する（[`SESSION_START.md`](SESSION_START.md) の Stop Condition 参照）
- 大きな理論上の判断をした場合は [`DECISIONS.md`](DECISIONS.md) に追記する
- 新たなリスク（用語の混乱、レイヤー侵犯等）に気づいた場合は [`RISK_REGISTER.md`](RISK_REGISTER.md) に記録する
- 理論固有の用語を新しく使う場合は [`../docs/04-glossary.md`](../docs/04-glossary.md) に追記する
- 変更が完了したら [`REVIEW_CHECKLIST.md`](REVIEW_CHECKLIST.md) に沿って自己レビューする
- 変更内容を [`CHANGELOG_AI.md`](CHANGELOG_AI.md) に記録する（何を・なぜ・どのAIが行ったか）
- 作業を終えるときは [`SESSION_END.md`](SESSION_END.md) のチェックリストを実施する

## 基本原則（このリポジトリ固有）

- **Engineering概念をOntologyへ持ち込まない**: Problem, Goal, Task, Plan, Action等は `docs/01-agent-ontology.md` に書かない（詳細は [`PRINCIPLES.md`](PRINCIPLES.md)）
- **用途依存の概念をPrimitiveにしない**: チェス・住宅設計・LLM・RAG・ロボット等の具体例は `examples/` に分離する
- **実装都合を理論へ持ち込まない**
- **結論を急がない**: 現時点で結論が出ていないものは無理に結論を書かず、[`../docs/05-open-questions.md`](../docs/05-open-questions.md) に残す。議論の変遷も価値である
- 指示されていない機能追加・リファクタリング・抽象化を行わない
- 秘密情報（APIキー・パスワード・トークン）をコードやコミットに含めない
- 不明点は推測で進めず、質問するか [`PROJECT_STATE.md`](PROJECT_STATE.md) に TODO として残す

## このリポジトリのドキュメント一覧

| ファイル | 役割 |
|---|---|
| [PRINCIPLES.md](PRINCIPLES.md) | このリポジトリ固有の執筆・議論原則 |
| [ARCHITECTURE.md](ARCHITECTURE.md) | 三層構造・docs構成 |
| [CODING_RULES.md](CODING_RULES.md) | 執筆規約 |
| [TASK_TEMPLATE.md](TASK_TEMPLATE.md) | タスク依頼用テンプレート |
| [REVIEW_CHECKLIST.md](REVIEW_CHECKLIST.md) | 完了前セルフレビュー用チェックリスト |
| [DECISIONS.md](DECISIONS.md) | 意思決定記録（ADR） |
| [CHANGELOG_AI.md](CHANGELOG_AI.md) | AIによる変更履歴 |
| [ROADMAP.md](ROADMAP.md) | ロードマップ |
| [PROJECT_STATE.md](PROJECT_STATE.md) | 現在の状態のスナップショット |
| [STACK.md](STACK.md) | 使用ツール（言語・フレームワークではなく執筆環境） |
| [TEST_STRATEGY.md](TEST_STRATEGY.md) | 検証方針（整合性チェックの方針） |
| [PROMPT_LIBRARY.md](PROMPT_LIBRARY.md) | 再利用可能なプロンプト集 |
| [SESSION_START.md](SESSION_START.md) | 作業開始前チェックリスト（Stop Condition含む） |
| [SESSION_END.md](SESSION_END.md) | 作業終了時チェックリスト |
| [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md) | マイルストーン公開前チェックリスト |
| [RISK_REGISTER.md](RISK_REGISTER.md) | リスク管理台帳 |
| [GLOSSARY.md](GLOSSARY.md) | 運用上の用語集（理論用語は `docs/04-glossary.md`） |

## AIツールごとの補足

- **Claude Code**: リポジトリ直下の `CLAUDE.md` がこのファイルを自動的に読み込みます（`@.ai/CLAUDE.md` によるインポート）。
- **Codex**: リポジトリ直下の `AGENTS.md` がこのファイルを参照します。
- **ChatGPT**: 自動読み込みの仕組みがないため、作業開始時にこのファイル（および関連ドキュメント）の内容を貼り付けるかアップロードしてください。
