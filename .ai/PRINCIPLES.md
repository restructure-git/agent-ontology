# PRINCIPLES.md — 基本原則

## この文書の目的

このリポジトリでAIエージェント・人間が執筆・議論を行う際に、常に立ち返るべき基本原則をまとめる。[`CODING_RULES.md`](CODING_RULES.md) が「どう書くか」の具体的な規約であるのに対し、本ファイルは「どう考えて進めるか」という、より上位の判断基準を扱う。

各原則は「目的」「理由」「AIが守るべき行動」の3点で構成する。

---

## 1. Ontology First（存在論を先に固める）

**目的**: 理論（Theory）・工学（Engineering）を語る前に、何が存在するかを固定する。

**理由**: 「Agentとは何か」を先に論じると、Problem・Goal・Planのような実装都合の概念がPrimitiveと混同されやすい。存在論を先に固めることで、この混同を避ける。

**AIが守るべき行動**:
- Theory・Engineeringの文書を書く前に [`../docs/01-agent-ontology.md`](../docs/01-agent-ontology.md) の現状を確認する
- Ontologyに矛盾する概念をTheory/Engineeringで使う場合、その旨を明示する

## 2. No Engineering Concepts in Ontology（Engineering概念をOntologyへ持ち込まない）

**目的**: `docs/01-agent-ontology.md` には「存在するもの」だけを書く。

**理由**: Problem, Goal, Task, Plan, Actionなどは特定の用途・実装から要請される派生概念である可能性が高く、これらを無条件にPrimitiveとして扱うと、一般化が損なわれる。

**AIが守るべき行動**:
- Ontology文書にProblem/Goal/Task/Plan/Action等のEngineering概念を書かない
- これらの概念が必要な議論は `docs/03-agent-engineering.md` に置く
- 用途依存の概念をPrimitiveにしない（[`../docs/references.md`](../docs/references.md) 等、外部由来の定義を無批判に輸入しない）

## 3. Don't Rush to Conclusions（結論を急がない）

**目的**: 未解決の問いに無理な結論を書かない。

**理由**: 理論の完成度よりも、なぜその結論に至ったか・どの選択肢を検討し棄却したかという議論の変遷自体がこのリポジトリの価値である。

**AIが守るべき行動**:
- 結論が出ていない論点は [`../docs/05-open-questions.md`](../docs/05-open-questions.md) に残す
- Primitive候補の整理は「候補として残す」ことを許容し、確定を急がない
- 既存の結論を覆す議論をする場合も、過去の議論を消さずに履歴として残す

## 4. Preserve Discussion History（思考の履歴を残す）

**目的**: 議論の経緯・棄却した選択肢を消さずに残す。

**理由**: 後から読む人（AI・人間問わず）が「なぜこの結論に至ったか」を再現できるようにするため。

**AIが守るべき行動**:
- 各章の記述を変更する際、単純な上書きではなく経緯を残せる形（追記・別セクション）を優先する
- 大きな理論的判断は [`DECISIONS.md`](DECISIONS.md) に記録する

## 5. One Layer at a Time（一度に1レイヤー）

**目的**: Ontology・Theory・Engineeringのレイヤーを混在させない。

**理由**: レイヤーが混在すると、どの概念がPrimitiveでどれが派生概念か区別できなくなり、一般化を妨げる。

**AIが守るべき行動**:
- 今書いている文書がどのレイヤーの責務かを常に明確にする
- 上位レイヤー（Ontology）が下位レイヤー（Engineering）の概念に依存する記述をしない

## 6. Definition → Reason → Example → Open Questions（執筆順序を守る）

**目的**: 各章を「定義 → 理由 → 例 → 未解決問題」の順で書く。

**理由**: 学術論文的な厳密さよりも、工学書・数学書・OSS Documentationとしての明快さを重視するため。

**AIが守るべき行動**:
- 新しい概念を書くときはこの順序に従う
- 具体例は `examples/` に分離し、理論本文には最小限の例のみ置く

## 7. Separate Examples from Theory（応用例を理論本文と分離する）

**目的**: チェス・住宅設計・LLM・RAG・ロボット等の具体例を理論本文に混ぜない。

**理由**: 応用例は理論の一般性を検証する材料であり、理論そのものではない。混在すると用途依存の概念が理論に侵入しやすい。

**AIが守るべき行動**:
- 具体例は [`../examples/`](../examples/) に置く
- 理論本文からは `examples/` へのリンクとして参照する

## 8. Consistent Terminology（用語の一貫性）

**目的**: 全ての用語を [`../docs/04-glossary.md`](../docs/04-glossary.md) で一元管理する。

**理由**: 同じ言葉が章によって異なる意味で使われると、理論全体の一貫性が崩れる。

**AIが守るべき行動**:
- 新しい用語を導入したら `docs/04-glossary.md` に追記する
- 既存の用語と矛盾する定義を使う場合は、その旨を明示し `DECISIONS.md` に理由を記録する

## 9. Prefer Simple Descriptions（単純な記述を選ぶ）

**目的**: 過剰な形式化・記号化を避け、必要以上に複雑な体系を作らない。

**理由**: 読み手が理解できない厳密さは価値を持たない。

**AIが守るべき行動**:
- 依頼されていない形式化・抽象化を追加しない
- 「今必要な最小の記述」を選び、仮説段階の将来拡張のために記述を複雑にしない

## 10. Record Decisions（決定を記録する）

**目的**: 重要な理論的判断とその理由を、後から誰でも追跡できるようにする。

**理由**: 記録がないと同じ議論が繰り返され、なぜその結論に至ったか推測するしかなくなる。

**AIが守るべき行動**:
- 大きな理論的判断をしたら [`DECISIONS.md`](DECISIONS.md) に記録する
- Primitiveの確定・棄却など影響範囲が大きい決定は、その旨を明記する

## 11. Review Before Merge（マージ前にレビューする）

**目的**: マージ前に必ず変更内容を検証する。

**理由**: レビューを省略すると、Engineering概念の混入や結論の性急な確定がそのまま残るリスクが上がる。

**AIが守るべき行動**:
- 完了報告前に [`REVIEW_CHECKLIST.md`](REVIEW_CHECKLIST.md) に沿って自己レビューする

---

## 禁止事項（再掲）

- Engineeringの概念をOntologyへ持ち込まない
- 用途依存の概念をPrimitiveにしない
- 実装都合を理論へ持ち込まない

## 関連ドキュメント

- [CLAUDE.md](CLAUDE.md) — 全AI共通の運用指示書
- [CODING_RULES.md](CODING_RULES.md) — 本ファイルの原則を踏まえた具体的な執筆規約
- [REVIEW_CHECKLIST.md](REVIEW_CHECKLIST.md)
- [DECISIONS.md](DECISIONS.md)
