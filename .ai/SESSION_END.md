# SESSION_END.md — 作業終了時チェックリスト

## この文書の目的

AIエージェントが作業（セッション）を終える前に確認すべき事項をまとめたチェックリスト。[`REVIEW_CHECKLIST.md`](REVIEW_CHECKLIST.md) が文書品質・レイヤー境界の観点のチェックであるのに対し、本ファイルは「セッションを正しく閉じる」ための運用面のチェックである。

## チェックリスト

- [ ] [`CHANGELOG_AI.md`](CHANGELOG_AI.md) を更新した（何を・なぜ・どのAIが変更したか）
- [ ] [`PROJECT_STATE.md`](PROJECT_STATE.md) を更新した（進行中の作業・既知の未解決点・ブロッカー・次にやること）
- [ ] [`REVIEW_CHECKLIST.md`](REVIEW_CHECKLIST.md) に沿って自己レビューを実施した
- [ ] 未完了事項を整理し、`PROJECT_STATE.md` の「次にやること」に反映した
- [ ] 次回作業の候補を挙げた（必要なら [`ROADMAP.md`](ROADMAP.md) の Now/Next も見直す）
- [ ] [`SESSION_START.md`](SESSION_START.md) のStop Conditionに該当する、未解決の確認事項が残っていないか確認した
- [ ] 新たに生まれた未解決の問いを [`../docs/05-open-questions.md`](../docs/05-open-questions.md) に反映した

## 未完了事項の扱い

タスクを最後まで終えられなかった場合は、終了前に以下を明記する。

- どこまで終わったか
- 何が残っているか
- 次回再開する際に最初に確認すべきこと

これらは [`PROJECT_STATE.md`](PROJECT_STATE.md) の「進行中の作業」「次にやること」に反映し、次のセッションが [`SESSION_START.md`](SESSION_START.md) を読むだけで再開できる状態にする。

## 関連ドキュメント

- [SESSION_START.md](SESSION_START.md)
- [REVIEW_CHECKLIST.md](REVIEW_CHECKLIST.md)
- [CHANGELOG_AI.md](CHANGELOG_AI.md)
- [PROJECT_STATE.md](PROJECT_STATE.md)
