# RELEASE_CHECKLIST.md — マイルストーン公開前チェックリスト

## この文書の目的

このリポジトリに「リリース」という概念があるとすれば、それはコードのビルド・公開ではなく、**理論の一区切り（マイルストーン）をタグ付けして公開すること**を指す。ここではその前に確認すべき事項をまとめる。

## チェックリスト

### 内容

- [ ] 対象範囲の章がすべて「定義 → 理由 → 例 → 未解決問題」の構成を満たしている
- [ ] レイヤー境界（Ontology/Theory/Engineering）の侵犯がない
- [ ] `docs/04-glossary.md` に主要な新規用語が反映されている
- [ ] `docs/05-open-questions.md` が最新の未解決点を反映している

### ドキュメント

- [ ] `README.md` の内容が現状と乖離していない（三層構造の説明、ロードマップ等）
- [ ] [`CHANGELOG_AI.md`](CHANGELOG_AI.md) に今回のマイルストーンまでの変更が記録されている
- [ ] [`PROJECT_STATE.md`](PROJECT_STATE.md) が最新化されている

### バージョン・ライセンス

- [ ] タグ・マイルストーン名が内容を反映している（例: `v0.1-ontology-draft`）
- [ ] ライセンス表記に問題がない

## 関連ドキュメント

- [REVIEW_CHECKLIST.md](REVIEW_CHECKLIST.md)
- [TEST_STRATEGY.md](TEST_STRATEGY.md)
- [CHANGELOG_AI.md](CHANGELOG_AI.md)
