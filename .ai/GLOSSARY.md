# GLOSSARY.md — 運用上の用語集

## この文書の目的

このファイルは **`.ai/` 運用ドキュメント内で使う、プロジェクト運営上の用語**を記録する。理論そのものの用語（Context, Transition Function, State, Problem, Goal, Protocol等）は [`../docs/04-glossary.md`](../docs/04-glossary.md) に記録すること。両者を混同しないこと自体が、このリポジトリの原則（Ontologyへの実装概念混入禁止）を反映している。

## 項目の説明

| 項目 | 説明 |
|---|---|
| 用語 | 用語そのもの |
| 定義 | このプロジェクト運営上の意味 |
| 関連ファイル | この用語が使われている主な運用ドキュメント |
| 備考 | 注意点 |

## 用語一覧

| 用語 | 定義 | 関連ファイル | 備考 |
|---|---|---|---|
| レイヤー境界 (Layer Boundary) | Ontology/Theory/Engineeringの各文書が守るべき依存方向の制約 | `PRINCIPLES.md`, `ARCHITECTURE.md` | 上位レイヤーが下位レイヤーの概念に依存してはならない |
| Primitive候補 | Ontologyにおいて「存在するもの」として提案されているが、まだ確定していない概念 | `../docs/01-agent-ontology.md` | 確定した概念とは区別して扱う |
| Open Question | まだ結論が出ていない、明示的に未解決として残されている問い | `../docs/05-open-questions.md` | 無理に結論を書かないことが原則 |

## 関連ドキュメント

- [ARCHITECTURE.md](ARCHITECTURE.md)
- [PRINCIPLES.md](PRINCIPLES.md)
- [../docs/04-glossary.md](../docs/04-glossary.md) — 理論用語の用語集（本体）
