# EigoQuest（えいごクエスト）公式ページ・サポート

GitHub Pages (`main` / root) で配信する、日本語の公式ランディングページ兼サポートサイトです。

- 公式ページ・サポート: https://nexoralabsx-code.github.io/eigoquest-support/
- プライバシーポリシー: https://nexoralabsx-code.github.io/eigoquest-support/privacy.html
- サイトマップ: https://nexoralabsx-code.github.io/eigoquest-support/sitemap.xml
- AI検索向け概要: https://nexoralabsx-code.github.io/eigoquest-support/llms.txt

## ファイル構成

- `index.html`：公式LP・無料A4サンプルプリント配布・料金表・FAQ・サポート・JSON-LD（`SoftwareApplication` / `FAQPage`）
- `privacy.html`：プライバシーポリシー
- `styles.css`：レスポンシブCSS（外部フォント不使用）
- `samples/`：無料A4サンプルPDF 3種（予習・復習・英単語書き取り、Stage 1範囲）
- `assets/`：Web最適化スクリーンショット・アイコン・OGP画像（1200×630）
- `robots.txt` / `sitemap.xml` / `llms.txt`：SEO・GEO基盤

ビルドや外部ライブラリは不要です。`.nojekyll` により静的ファイルをそのまま配信します。

## 更新時の確認

- プライバシーに関する記述は、アプリの実装・設定と照合してください。変更時はポリシーの改定日も更新します。
- ユーザー可視箇所に特定の検定団体名を含めないでください。
- 学習データの復元とApp Storeの購入復元を区別してください。
- PC・スマートフォンで表示、FAQの開閉、キーボード操作、PDFとストアリンクを確認してください。
- 広告、解析、Cookieを設定する処理、フォーム、外部フォントは使用していません。
- アプリ本体のソース、署名・API設定、利用者の記録をこのリポジトリに含めないでください。
- 検証用ファイルはGit対象外の `.build-artifacts/` に保存します。

ローカルプレビュー: `python3 -m http.server 8765 --bind 127.0.0.1`
