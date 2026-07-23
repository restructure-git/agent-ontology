# ARCHITECTURE.md — 三層構造とdocs構成

## この文書の目的

このリポジトリの「構造」——三層構造（Ontology / Theory / Engineering）とdocsディレクトリの構成——を記述し、AIエージェントと人間の執筆者が同じメンタルモデルを持てるようにする。ソフトウェアの構成図に相当するものを、理論書の構成図として記す。

## 全体構成

```mermaid
graph TD
    Ontology["Agent Ontology<br/>(存在するものだけ)"] --> Theory["Agent Theory<br/>(Agentの定義)"]
    Theory --> Engineering["Agent Engineering<br/>(実装論)"]
    Ontology -.->|参照| Glossary["Glossary"]
    Theory -.->|参照| Glossary
    Engineering -.->|参照| Glossary
    Ontology -.->|未解決点| OpenQuestions["Open Questions"]
    Theory -.->|未解決点| OpenQuestions
    Engineering -.->|未解決点| OpenQuestions
    Engineering -.->|具体例| Examples["examples/"]
```

依存の向きは常に上位（Ontology）→下位（Engineering）です。下位レイヤーの概念を上位レイヤーが参照することは禁止しています。

## 主要コンポーネント（docs/）

| 文書 | 役割 |
|---|---|
| [`docs/00-introduction.md`](../docs/00-introduction.md) | この理論を作る背景・問題意識 |
| [`docs/01-agent-ontology.md`](../docs/01-agent-ontology.md) | 最重要文書。存在するものだけを書く。Primitive候補と議論の経緯 |
| [`docs/02-agent-theory.md`](../docs/02-agent-theory.md) | OntologyのPrimitiveを用いてAgent・Autonomous Agent・Multi Agentを定義 |
| [`docs/03-agent-engineering.md`](../docs/03-agent-engineering.md) | Theoryを利用した実装論。Problem/Goal/Plan/Action/Workflow/Memory/Tool/MCP/RAG/LLM等 |
| [`docs/04-glossary.md`](../docs/04-glossary.md) | 全用語の定義 |
| [`docs/05-open-questions.md`](../docs/05-open-questions.md) | 未解決問題のみを書く |
| [`docs/references.md`](../docs/references.md) | 参考資料（論文・書籍・Web・GitHub） |

## ディレクトリ構成

```
agent-ontology/
├── README.md
├── LICENSE
├── .gitignore
├── CLAUDE.md
├── AGENTS.md
├── .ai/                # AIエージェント向け運用ドキュメント
├── docs/               # 理論書本体（三層構造 + 用語集 + 未解決問題 + 参考資料）
├── examples/           # 理論本文と分離した具体例（チェス・住宅設計・LLM・RAG・ロボット等）
└── assets/             # 図表・画像
```

## レイヤー間の関係

- **Agent Ontology → Agent Theory**: Theoryで定義するAgent・Autonomous Agent・Multi AgentはすべてOntology上のPrimitiveの組み合わせとして記述される
- **Agent Theory → Agent Engineering**: Engineeringで扱うProblem・Goal・Plan等は、Theory上のAgent定義を前提として初めて意味を持つ派生概念として導入される
- **Examples**: 理論の一般性を検証する材料であり、理論本文には含めない

## 重要な設計判断

このセクションで扱いきれない詳細な意思決定の経緯は [DECISIONS.md](DECISIONS.md) を参照してください。
