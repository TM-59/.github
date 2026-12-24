# .github

このアカウントの repo に共通の既定ファイルを置く repo です。

自前の物を持たない repo には、ここのファイルが既定で出ます(Issue テンプレートは「New issue」の画面に、`SECURITY.md` は公開 repo の Security タブに)。

| 型 | ファイル | 使う時 |
|---|---|---|
| 機能・改善 | `.github/ISSUE_TEMPLATE/feature.md` | 新しい機能・改善・マイルストーン |
| 不具合 | `.github/ISSUE_TEMPLATE/bug.md` | 期待と違う動き(再現手順・期待・実際・影響) |
| 調査・研究 | `.github/ISSUE_TEMPLATE/research.md` | 問い・測り方・採否の決まりを先に固定する調査 |
| 本人の作業 | `.github/ISSUE_TEMPLATE/human.md` | 認証・支払い・画面の操作など、本人の操作が要る作業 |
| セキュリティの方針 | `SECURITY.md` | 脆弱性を見つけた時。公開の Issue に書かず、Security タブの Report a vulnerability(非公開の脆弱性報告)で送る |

Issue テンプレートのどの型も、目的・背景・範囲・進め方・完成の定義(確かめ方つき)・やらないこと・根拠の欄を持ちます。
閉じてよいかは「完成の定義」の項目がすべて確かめられたかで判断します。

仕組みは GitHub の公式文書 [Creating a default community health file](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file) のとおりです。

この repo の中身は [MIT License](LICENSE) で使えます(LICENSE は既定のファイルにならないので、他の repo にはそれぞれの LICENSE が要ります)。
