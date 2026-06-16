# sumaho-preview

- プロジェクト名: `sumaho-preview`
- 目的: スマホでHTMLを貼り付けて、その場でプレビューできる1枚もの静的サイト
- 公開URL: https://sumaho-preview.pages.dev

## 構成
- `index.html` のみ
- ビルド不要

## これからの引き継ぎ
1. GitHubで `sumaho-preview` リポジトリを新規作成
2. `git init` して `main` ブランチでコミット
3. GitHubに `push`
4. Cloudflare PagesでGitHub連携
   - フレームワークプリセット: なし（None）
   - ビルドコマンド: 空欄
   - 出力ディレクトリ: `/`
   - 自動デプロイ: `main`
5. 動作確認: https://sumaho-preview.pages.dev

## 注意
- 既存ポータル(`iitomos-tools`等)には統合しない
- `dev/apps/_drafts/` から独立した新規リポジトリとして管理する
- Cloudflare Pagesは必ずGitHub連携で運用する。`wrangler pages deploy`の手動デプロイだけではなく、GitHubへのpushで自動反映される設定にする