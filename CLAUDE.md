# .github / このアカウントの既定のコミュニティ健全性ファイル

自前の物を持たない repo に GitHub が既定で出すファイル(Issue テンプレート・`SECURITY.md`)を置く公開 repo。
仕組みは GitHub の公式文書「Creating a default community health file」。`LICENSE` は既定のファイルにならず、この repo だけに効く。

## 置いている物と正
| ファイル | 正 | 写し方・直し方 |
|---|---|---|
| `.github/ISSUE_TEMPLATE/{feature,bug,research,human}.md`・`config.yml` | 管理用の非公開 repo の `rules/issue-templates/`(この repo は写し) | `tm issue export --lang en <dir>` で書き出し、`<dir>/.github/ISSUE_TEMPLATE/` をここへ写す。ここで手で直さない |
| `SECURITY.md` | この repo | 報告先は GitHub の非公開の脆弱性報告だけ。メールや外部のフォームを書かない |
| `README.md`・`LICENSE`(MIT) | この repo | 既定のファイルを足したら README の表に 1 行 |

写しが正と一致するかは、`tm issue export <empty-dir>` の後に `diff -r <empty-dir>/.github .github` が空であること(`<empty-dir>` は書き出し先の空のディレクトリ)。

## 試験・CI
- コードが無いので試験の入口(`Makefile`・`test-plan.json`)と workflow は置かない。確かめは上の `diff -r` と、公開の md の検査。
- Dependabot の対象のマニフェストも無い(`dependabot.yml` を置かない)。

## 守ること
- 公開 repo。commit・PR・Issue に生成 AI の署名を付けない。非公開の repo の名前・手元のパス・内部の道具の名前を md に書かない(commit 前と PR マージ前に公開の md の検査を通す)。
- 変更は branch と PR で、本文に `Closes #<n>` と受入の照合。squash しない。

## ブランチ

- 作業ブランチ → `dev`(開発・検証)への PR → 本番の取り込みは `dev` → `main` の PR(merge commit)だけ。`main` は本番で保護あり(PR 必須・force push と削除の禁止)。`main` へ直接 push しない。
