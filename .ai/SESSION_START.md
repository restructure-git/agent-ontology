# SESSION_START.md — 作業開始前チェックリスト

## この文書の目的

AIエージェントが新しい作業（セッション）を始める前に、必要な文脈を確実に把握するためのチェックリスト。[`CLAUDE.md`](CLAUDE.md) の「読む順序」を、実行可能なチェックリストの形に落とし込んだもの。

## チェックリスト

- [ ] [`CLAUDE.md`](CLAUDE.md) を読んだ（全AI共通の運用指示書）
- [ ] [`PRINCIPLES.md`](PRINCIPLES.md) を読んだ（このリポジトリ固有の執筆原則）
- [ ] [`PROJECT_STATE.md`](PROJECT_STATE.md) を確認した（現在の状況・既知の未解決点・ブロッカー）
- [ ] [`ROADMAP.md`](ROADMAP.md) を確認した（このタスクが方向性と矛盾しないか）
- [ ] [`CHANGELOG_AI.md`](CHANGELOG_AI.md) を確認した（直近の変更内容）
- [ ] [`DECISIONS.md`](DECISIONS.md) を確認した（関連する過去の意思決定がないか）
- [ ] 作業範囲（Scope / Out of Scope）を明確化した（[`TASK_TEMPLATE.md`](TASK_TEMPLATE.md) 参照）
- [ ] Stop Condition（下記）に該当しないか確認した

## Stop Conditionとは

以下のいずれかに該当する場合、執筆を進める前に必ずユーザーに確認する。

- 要求が曖昧で複数の記述方針が考えられ、選択によって理論全体への影響が大きく変わる
- Ontologyの結論を確定させる（Open Questionsから除去する）必要が生じる
- Engineering概念をOntology/Theoryに持ち込む必要が生じる（レイヤー境界の侵犯）
- [`ARCHITECTURE.md`](ARCHITECTURE.md) や [`PRINCIPLES.md`](PRINCIPLES.md) に反する記述が必要になる
- 完了条件（Acceptance Criteria）が達成不能、または矛盾している

## 作業開始時の推奨フロー

1. 上記チェックリストを一通り確認する
2. タスクを [`TASK_TEMPLATE.md`](TASK_TEMPLATE.md) の形式で整理する（すでに整理済みならそのまま使う）
3. Stop Conditionに該当しないか確認する。該当する場合はユーザーに確認してから着手する
4. 執筆に着手する（[`CODING_RULES.md`](CODING_RULES.md) に従う）

## 関連ドキュメント

- [CLAUDE.md](CLAUDE.md)
- [PRINCIPLES.md](PRINCIPLES.md)
- [TASK_TEMPLATE.md](TASK_TEMPLATE.md)
- [SESSION_END.md](SESSION_END.md) — セッション終了時のチェックリスト
