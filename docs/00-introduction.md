# 00. Introduction

## 目的

この章の目的は、なぜこの理論体系を作る必要があるのかという背景・問題意識を記述することである。結論やAgentの定義そのものはここでは扱わない（それは [01-agent-ontology.md](01-agent-ontology.md) 以降の役割である）。

## 背景・問題意識

### 「AI Agent」という言葉の曖昧さ

「AI Agent」という語は、単純なLLM呼び出しのラッパーから、自律的に計画・実行するマルチステップシステム、複数のAIが協調するMulti-Agent Systemまで、極めて広い対象を指して使われている。この曖昧さは、実装者間・研究者間・製品間でのコミュニケーションコストを増大させている。

<!-- TODO: 具体的な用例・混乱の事例を追記する -->

### EngineeringとOntologyの混在

多くのAgent論・フレームワークのドキュメントは、「Agentとは何か」を論じる際に、実装上の都合（Problemをどう解くか、Goalをどう達成するか、Planをどう立てるか）から出発する。これは実装論（Engineering）としては自然だが、それをそのまま存在論（Ontology）や理論（Theory）の定義に流用すると、特定の実装パラダイムに理論全体が縛られてしまう。

<!-- TODO: 具体的なフレームワーク・論文における混在の例を追記する -->

### Problem・GoalをPrimitiveとして扱うことへの疑問

多くの定式化は「Agent = Problemを解く/Goalを達成するもの」から出発する。しかしProblemやGoalが本当にAgentの必要条件（Primitive）なのか、あるいは特定の応用・観測者の視点から派生した概念なのかは、自明ではない。この問いを検討せずに理論を組み立てることの妥当性に疑問がある。

<!-- TODO: この疑問を深掘りする議論を追記する。関連: 05-open-questions.md -->

### 理論を階層分離する必要性

上記の問題は、Ontology（存在するもの）・Theory（Agentの定義）・Engineering（実装論）を明確に分離しないまま議論することから生じていると考えられる。本リポジトリはこの三層構造を採用し、各層の責務を固定することで曖昧さを減らすことを試みる。

## この理論体系の構成

- [01-agent-ontology.md](01-agent-ontology.md) — 存在論。Primitive候補の整理
- [02-agent-theory.md](02-agent-theory.md) — 理論。Agent・Autonomous Agent・Multi Agentの定義
- [03-agent-engineering.md](03-agent-engineering.md) — 工学。実装論
- [04-glossary.md](04-glossary.md) — 用語集
- [05-open-questions.md](05-open-questions.md) — 未解決問題
- [references.md](references.md) — 参考資料

## 未解決問題

この章自体の記述に関する未解決点は、進行に応じて [05-open-questions.md](05-open-questions.md) に追記する。
