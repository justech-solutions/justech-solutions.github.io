# justech-solutions.github.io

JUSTECH SOLUTIONS のアプリのページです（GitHub Pages）。

| ページ | URL |
|---|---|
| トップ：アプリの一覧（日本語・英語） | https://justech-solutions.github.io/ |
| NetTool for Engineers 紹介ページ（日本語・英語） | https://justech-solutions.github.io/nettool/ |
| NetTool for Engineers プライバシーポリシー | https://justech-solutions.github.io/nettool/privacy-policy.html |

`nettool/privacy-policy.html` の元は、NetTool のリポジトリの `store/privacy-policy.md`（日本語）と `store/privacy-policy-en.md`（英語）です。
そちらを直したら `store/tools/make_policy_html.py` で作り直して、ここに写します。

`nettool/index.html` は手で書いた 1 枚の HTML です（外のフォント・スクリプト・アクセス解析は使わない）。
画像（`nettool/images/`）は NetTool のリポジトリの `store/microsoft/graphics/en/`（Windows）と
`store/graphics/en/phone/`（Android）から、幅 1280 / 540 に縮めて WebP にしたものです。
日本語の画像は `nettool/images/ja/` にあり、元は同じ場所の `ja/` です。文は `class="ja"` と `class="en"` で両方書きます。
Google Play で公開したら、「Android — coming soon」の所を Play へのボタンに替えます。

トップの `index.html` はアプリの一覧です。公開したアプリを足すときは、`<article class="app">` を 1 つ写して書き換えます。
日本語と英語の文は `class="ja"` と `class="en"` で両方書きます。画像は `images/` に置きます（スクリーンショットは 1280 x 720 の WebP）。
