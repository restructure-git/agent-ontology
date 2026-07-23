# ROADMAP.md — ロードマップ

プロジェクトの中長期的な方向性を示す。ここでは「今・次・その先」の粒度で優先順位を明示する。

## 使い方

- 定期的に見直し、完了した項目は [CHANGELOG_AI.md](CHANGELOG_AI.md) に移動する
- AIエージェントは新しい提案をする際、ここに書かれた方向性と矛盾しないか確認する

## Now（現在取り組み中）

- `docs/` の雛形整備（各章の目的・構成を明文化）
- `docs/01-agent-ontology.md` におけるPrimitive候補の洗い出しと議論の開始

## Next（次に着手予定）

- Agent Ontologyの一次案の充実（Context等の候補を深掘り）
- `docs/02-agent-theory.md` の草稿着手（Agent / Autonomous Agent / Multi Agentの定義）
- `docs/04-glossary.md` の主要用語の定義充実

## Later（将来的に検討）

- `docs/03-agent-engineering.md` の整備（Problem/Goal/Plan/Action/Workflow/Memory/Tool/MCP/RAG/LLM）
- `examples/` への具体例追加（チェス、住宅設計、LLM、RAG、ロボット等）
- `docs/references.md` の充実

## やらないこと（Non-Goals）

- Agentの実装・ライブラリ化
- 特定のフレームワーク（LangChain, AutoGPT等）に依存した記述
- 未解決の問いを期限までに無理に確定させること
