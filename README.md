# agent-ontology

AI時代の「Agent」を一般化して記述するための理論書リポジトリです。

**このリポジトリはOSSですが、ライブラリではありません。** コードを書くことを目的とせず、Agentという概念を学術的・工学的に定義する「理論書」をGitHub上で管理するプロジェクトです。運用面の構成・思想は [ai-project-template](https://github.com/) を継承しています。

## 目的

「AI Agent」という言葉は、Autonomous Agent、Multi-Agent System、LLM Agent、Tool-using Agentなど、文脈によって指す対象が大きく異なるまま広く使われています。特に、

- Agentという概念そのもの（存在論: Ontology）
- Agentとは何かという理論的定義（理論: Theory）
- Agentをどう作るかという実装論（工学: Engineering）

がしばしば区別なく語られ、Problem・Goal・Planのような**実装都合の概念が、存在論のPrimitiveであるかのように**扱われてしまうことが多くあります。このリポジトリは、この3つの層を意図的に分離し、Agentを一般化して記述できる理論体系を積み上げることを目的とします。

## 三層構造

```
Agent Ontology
      ↓
Agent Theory
      ↓
Agent Engineering
```

| レイヤー | 責務 | 対応する文書 |
|---|---|---|
| Agent Ontology | **存在するものだけ**を記述する。Context等のPrimitive候補を整理し、結論を急がない | [docs/01-agent-ontology.md](docs/01-agent-ontology.md) |
| Agent Theory | Ontology上のPrimitiveを用いて、Agent・Autonomous Agent・Multi Agentを定義する | [docs/02-agent-theory.md](docs/02-agent-theory.md) |
| Agent Engineering | Theoryを前提として、Problem・Goal・Plan・Action・Workflow・Memory・Tool・MCP・RAG・LLMなど実装寄りの概念を扱う | [docs/03-agent-engineering.md](docs/03-agent-engineering.md) |

上位のレイヤーは下位のレイヤーに依存できますが、逆は許されません。Engineering固有の概念をOntologyに持ち込むことは禁止事項としています（詳細は [.ai/PRINCIPLES.md](.ai/PRINCIPLES.md) 参照）。

## 設計思想

- **Ontologyから始める**: 「何が存在するか」を決めずに「Agentとは何か」を論じると、実装都合の概念（Problem, Goal, Task, Plan, Action等）がPrimitiveと混同される。まず存在論を固定し、その上に理論・工学を積む
- **結論を急がない**: 現時点で正解が決まっていない問いは、無理に結論を書かず [docs/05-open-questions.md](docs/05-open-questions.md) に残す
- **思考の履歴を残す**: 理論が完成することよりも、なぜその結論に至ったか・どの選択肢を検討して棄却したかという議論の変遷自体を価値とする（[.ai/DECISIONS.md](.ai/DECISIONS.md) 参照）
- **用途依存の概念をPrimitiveにしない**: チェス・住宅設計・LLM・RAG・ロボットなど個別の応用例は [examples/](examples/) に分離し、理論本文に混ぜない

## なぜOntologyから始めるのか

多くのAgent論は、いきなり「Agent = Problem解決者」のような定義から出発する。しかしProblemやGoalが本当にAgentにとって不可欠なPrimitiveなのか、それとも特定の実装・用途に依存した派生概念なのかは自明ではない。この問いに答えないまま理論を組み立てると、Engineering上の都合がOntologyに侵食し、一般化を妨げる。本リポジトリはこの前提を疑うところから始める。

## 対象読者

- Agentという概念を実装から切り離して整理したいエンジニア・研究者
- LLM・Multi-Agentシステムの設計において、用語の混乱に困っている実務者
- 「Agentとは何か」という問いを哲学的・数学的に検討したい読者

## ロードマップ

現在の進捗・優先順位は [.ai/ROADMAP.md](.ai/ROADMAP.md) と [.ai/PROJECT_STATE.md](.ai/PROJECT_STATE.md) を参照してください。概要は以下の通りです。

- **Now**: `docs/` の雛形整備、Ontology Primitive候補の洗い出しと議論の開始
- **Next**: Agent Ontologyの一次案の充実、Agent Theoryの草稿着手
- **Later**: Agent Engineeringの整備、`examples/` への具体例（チェス・住宅設計・LLM・RAG・ロボット等）の追加

## ディレクトリ構成

```
agent-ontology/
├── README.md                      # このファイル
├── LICENSE                        # MIT License
├── .gitignore
├── CLAUDE.md                      # Claude Code用エントリポイント（.ai/CLAUDE.mdを参照）
├── AGENTS.md                      # Codex等のAIエージェント用エントリポイント
├── .ai/                           # AIエージェント向け運用ドキュメント（ai-project-templateを継承）
├── docs/                          # 理論書本体
│   ├── 00-introduction.md         # 背景・問題意識
│   ├── 01-agent-ontology.md       # 存在論（最重要文書）
│   ├── 02-agent-theory.md         # Agentの理論的定義
│   ├── 03-agent-engineering.md    # 実装論
│   ├── 04-glossary.md             # 用語集
│   ├── 05-open-questions.md       # 未解決問題
│   └── references.md              # 参考資料
├── examples/                      # 理論本文とは分離した具体例
└── assets/                        # 図表・画像等
```

## 執筆方針

各章は次の順序で書くことを基本とする。

```
定義 → 理由 → 例 → 未解決問題
```

学術論文的な厳密さよりも、工学書・数学書・OSS Documentationに近い明快さを重視する。詳細は [.ai/PRINCIPLES.md](.ai/PRINCIPLES.md) および [.ai/CODING_RULES.md](.ai/CODING_RULES.md) を参照。

## ライセンス

[MIT License](LICENSE)
