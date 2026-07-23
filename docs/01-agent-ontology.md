# 01. Agent Ontology

## この章の目的

**このリポジトリで最重要の文書。** ここでは「存在するもの」だけを書く。

Problem, Goal, Task, Plan, Actionなどの概念は、この章には**書かない**。これらはEngineering（[03-agent-engineering.md](03-agent-engineering.md)）に属する派生概念である可能性が高く、Primitiveと混同してはならない（理由は [00-introduction.md](00-introduction.md) を参照）。

現時点では結論を固定しない。Primitive候補を整理し、議論の経緯を残すことを優先する（[.ai/PRINCIPLES.md](../.ai/PRINCIPLES.md) 原則3, 4）。

## 執筆方針

各Primitive候補について、以下の順で記述する。

1. **定義**: 候補となる概念の記述
2. **理由**: なぜこれがPrimitiveの候補として挙がるのか
3. **例**: 最小限の例（詳細な応用例は [examples/](../examples/) へ）
4. **未解決問題**: この候補に関して残っている疑問（[05-open-questions.md](05-open-questions.md) へのリンク）

## Primitive候補

<!--
ここに候補ごとの節を追加していく。
現時点でリポジトリ初期設定時点の指示に含まれている候補: Context。
確定した結論ではなく、あくまで「検討対象」として記述すること。
-->

### Context（候補）

**定義**: TODO — まだ確定していない。

**理由**: TODO — なぜContextがPrimitive候補として挙がるのかを記述する。

**例**: TODO（詳細例は [examples/](../examples/) へ分離する）。

**未解決問題**: Contextだけで十分か。[05-open-questions.md](05-open-questions.md) の該当項目を参照。

<!-- 他のPrimitive候補が浮上した場合、ここに節を追加する -->

## 明示的に扱わない概念

以下は本章では扱わない。これらはEngineering層（[03-agent-engineering.md](03-agent-engineering.md)）の概念である。

- Problem
- Goal
- Task
- Plan
- Action

これらをOntologyのPrimitiveとして扱うべきかどうかという問い自体は、未解決の論点として [05-open-questions.md](05-open-questions.md) に記録する（「Problemは導出概念か」「Goalは導出概念か」等）。

## 議論の経緯

<!--
ここに時系列で議論の経緯を追記していく。棄却した選択肢も消さずに残すこと。
書式例:
### [YYYY-MM-DD] 議論のタイトル
- 論点:
- 検討した立場:
- 現時点の暫定的な扱い:
-->

<!-- TODO: 最初の議論をここに追記する -->

## 未解決問題

このOntology全体に関わる未解決問題は [05-open-questions.md](05-open-questions.md) にまとめている。
