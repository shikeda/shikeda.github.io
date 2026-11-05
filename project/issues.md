# 未解決事項一覧 (Open Issues)

このファイルは、`governance/review-trials/`（リポジトリ直下、非公開）に記録された各 Review Trial のうち、
**現時点で未解決のまま残っている項目**をまとめたものである。Review Trial で見つかった問題の大半は
その場で修正・検証済みだが、本ファイルに挙げる項目は、プロジェクトオーナーの判断や、まとまった作業量を
要するため、意図的に手を付けずに記録のみされている。

各 Review Trial の詳細な経緯・根拠・検証記録は、`governance/review-trials/REVIEW_TRIAL_NNN.md` を参照。

2026年7月28日時点の状況（§1 は2026年11月5日に更新）。

---

## 1. 翻訳状況に関する項目 (Translation Status)

現時点で未解決の項目はない。

以前ここに記載していた次の2件は、いずれも解決済みである。

- `05-annotation-policy/` の `05-03`〜`05-07` の英語版（本文が日本語のまま残っていた）:
  全ページ翻訳済み。`05-05`、`05-06` の見出し重複も解消している。
- `06-04-vscode-texlive.en.md`（意図的な要約）: 2026年8月1日に全訳完了。

翻訳状況の最新の一覧は [translation-backlog.md](./translation-backlog.md) を参照。

---

## 2. その他の未対応バックログ項目 (Non-blocking, Still Open)

Requires Confirmation ではなく Allowed 相当だが、記事内容そのものへの影響が小さいため
その場では対応せず、backlog として記録されたままになっている項目。

| # | 出典 | 内容 | 対象ファイル |
| --- | --- | --- | --- |
| 1 | Trial 001 F2 | `krm_main`／`krm_notes`／`krm_wakun` 等への言及がプレーンテキストのままで、ハイパーリンク化されていない | `02-data-overview/02-03-headword-chars.*.md` ほか |
| 2 | Trial 002 F3 | 兄弟関係にある概念ページ（`03-02-types-of-entries`、`03-03-concepts-char`）への相互参照リンクがない | `03-entry-data-model/03-01-data-structure.*.md` |
| 3 | Trial 003 NB1 | セクション索引ページが、要約ではなく本文記事のヘッダーをそのまま複製している | `01-introduction/_index.ja.md`, `_index.en.md` |
| 4 | Trial 003 NB2 | `weight` の値が言語版間で不一致（ja: 2 / en: 3）。現状表示への影響はない | `01-introduction/01-01-introduction.ja.md`, `.en.md` |
| 5 | Trial 007 NB1 | 「その他」節への参照リンクの一文が、他の節と異なり表の前後で重複している | `07-progress/2.md` |
| 6 | 05-03 翻訳時 (2026-07-28) | 声点表記が古い翻刻方針のまま（声点無し `@` → `_`、濁声点 `"` → `V` に統一する必要あり）。`05-03-jitaichu-formats.{ja,en}.md`、`05-04-onchu-problems.{ja,en}.md` は修正済み。全体的な見直しは後回しにしている | `08-case-studies/08-02-miru.md`、`08-case-studies/08-04-kana-split.md` ほか、声点付き和訓・音注を含む可能性のある全ページ |

---

## 3. 解決済み項目について

上記以外の Requires Confirmation 項目（Trial 001〜014 の UR1〜UR7 等、多数）は、
すべてプロジェクトオーナーの確認を経て解決済み・クローズ済みである。個別の経緯は
各 `governance/review-trials/REVIEW_TRIAL_NNN.md` を参照。

---

## 更新履歴

- 2026-07-28: `content/docs/krm/project/issues.md` として作成、公開を避けるためリポジトリ直下
  `project/issues.md` に移動。
- 2026-07-28: 項目6（声点表記の古い翻刻方針）を追加。
- 2026-07-28: 項目6を更新（05-04 も修正済みに反映）、項目7（05-04 の記載漏れ・脱字の疑い）を追加。
- 2026-07-28: 項目7を解決済みとして削除。脱字はプロジェクトオーナーが `05-04-onchu-problems.ja.md` を直接修正。
  「同音字注」「仮名音注」「声点」の本文は `08-05-dhsjr.md` の記述を要約のうえ ja/en 両版に追記。
- 2026-11-05: §1（翻訳状況）を更新。`05-03`〜`05-07` の英語版と `06-04` の英語版が翻訳済みであることを
  `translation-backlog.md` で確認し、未翻訳・要約の記載を解決済みとして整理。
