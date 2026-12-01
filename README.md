# Auto Research Digest

`Auto Research Digest` は、LLM、AI、AI Agent の導入判断を、一次情報と論文から整理して公開するリサーチサイトです。

Auto Research Digest is a public research publication about adopting, evaluating, and operating LLMs, generative AI, and AI agents. The site separates source-backed facts from editorial interpretation and keeps the Japanese and English editions aligned.

公開サイト:

- [https://research.notelligent.app/](https://research.notelligent.app/)
- 移行前 URL: [https://ymuichiro.github.io/auto-research-skill/](https://ymuichiro.github.io/auto-research-skill/)

主要な公開ページ:

- [AI Agents トピック](https://research.notelligent.app/topics/ai-agents/)
- [AIエージェント評価の記事](https://research.notelligent.app/2026-07-11-agent-evaluation-measures-execution-path.html)

## 目的

- 公式ドキュメント、公式 announcement / release、論文を根拠に、特定ベンダーから独立しつつ本稿の判断が見える記事を継続公開する
- 記事を日本語 / 英語の両方で生成し、GitHub Pages + custom domain で配信する
- shared template と shared CSS を使い、記事追加時にページ個別のデザイン調整を不要にする

## 運用方針

- 通常運用は週 1 本の公開を基本とする
- 新規記事や大幅改稿では、調査の入口として20件以上の一次情報URLを収集する。本文で全件に触れることは求めない
- `publishedSources` には、公式ドキュメント、ベンダー公式 announcement / release / launch / product update、論文のみを載せる
- ニュースサイト、ブログ、SNS、第三者著作物は探索に使えても公開根拠には載せない
- 週次で単独テーマが薄い場合は、公開を遅らせるか問いを立て直す。roundup は、2 から 4 個のシグナルが同じ判断を支える場合だけ用いる
- 遡及記事では、その記事日付以前に公開された一次情報のみを使う

## リポジトリ構成

- `content/articles/`
  記事ソース。各記事は `meta.json`、`body.ja.html`、`body.en.html` を持つ
- `codex/rules/`
  Codex が週次記事作成と公開確認で使うコマンド許可ルール
- `guidelines/`
  情報収集、表現、デザインの運用ルール
- `scripts/`
  サイト生成、検証、新規記事作成用スクリプト
- `src/styles/`
  shared CSS
- `public/`
  ビルド生成物
- `.agents/skills/auto-research-digest-author/`
  この repo 専用の執筆スキル

## 記事契約

各記事ディレクトリ:

- `content/articles/<YYYY-MM-DD>-<slug>/meta.json`
- `content/articles/<YYYY-MM-DD>-<slug>/body.ja.html`
- `content/articles/<YYYY-MM-DD>-<slug>/body.en.html`

出力先:

- `public/YYYY-MM-DD-slug.html`
- `public/en/YYYY-MM-DD-slug.html`

## 開発コマンド

```bash
pnpm install --frozen-lockfile
pnpm new:article --date YYYY-MM-DD --slug topic-slug
pnpm build
pnpm validate
pnpm dev
pnpm test:spatial          # 日英・PC/スマートフォン幅の操作、履歴、共有URL
pnpm test:spatial:accessibility # キーボード、動きを減らす設定、表示サイズ変更
pnpm test:spatial:quality  # 全記事・全章、ページ種別、通信失敗、サブパス配信
pnpm verify:disclosures   # 新しい画面の目次・出典・関連記事
```

本文にはデザイン用のクラスや色を指定する必要はありません。
[記事テンプレートの使い方](guidelines/article-template.md)と[内容構造の雛形](templates/article/visual-blocks.html)を使い、`PREVIEW_ARTICLE=YYYY-MM-DD-topic-slug pnpm dev`で下書きを確認できます。
ブラウザー検証の初回は`pnpm exec playwright install chromium webkit`を実行します。

トップ・トピック・記事は、共通のワークスペースを使います。スクロール位置から候補の移動と折りたたみ量を決め、本文では一章を開いて読みます。長い章は本文の中を通常どおりスクロールできます。URL、章のハッシュ、ブラウザーの戻る・進む、言語切り替えに対応します。OS の「視差効果を減らす」設定では動きを止めます。

トップでは全公開記事を連続して手繰れます。既存の2ページ目以降のURLと、JavaScriptを使わない表示のページ分割は保持しています。トピック内では、そのテーマの記事だけを手繰り、テーマガイドも同じ読書面で開けます。

トップでは月を細い区切りとして表示し、全記事を一続きに手繰れます。月の選択を挟まずに各記事が前面に開き、記事面のクリックで本文を開きます。月の一覧は、その月の最初の記事へのショートカットです。独立したタイムライン画面は廃止し、旧 `/timeline/` と `/en/timeline/` は月・記事指定を引き継いで各言語のトップへ転送します。

画面は共通ワークスペースに一本化しています。旧画面への切り替え・障害時の復帰は廃止し、読み込み失敗時は再試行を表示します。旧 `?view=static` URLも新しい画面で開きます。検索向けの本文HTMLと印刷用本文は保持します。記事の本文JSONは選択時に読み込み、初期表示で全記事の本文を転送しません。共有・コピーには公開URLを使用し、コピーでは現在の章も含めます。

`test:design` / `test:motion` / `test:navigation` などの従来のコマンドは新しい共通テストへ接続しています。新UIの検証結果は `output/spatial-site/` に保存されます。スマートフォン幅のブラウザーエミュレーションは実機の検証とは区別してください。`test:authoring` は出力を再生成するため、上記のブラウザーテストと同時に実行しないでください。

## ローカル検証と公開

PR を出す前は、Node.js 22 と `package.json` に記載された pnpm で以下を順に実行します。PR には `git rev-parse HEAD` の値、実行したコマンドと結果、未実施の項目を記録してください。

```bash
pnpm install --frozen-lockfile
pnpm exec playwright install chromium webkit
export SITE_URL=https://research.notelligent.app/
pnpm build
pnpm validate
node scripts/test-indexability.mjs
pnpm test:authoring
pnpm test:spatial
pnpm test:timeline-preview
pnpm test:navigation-drawer
pnpm test:illustrations
pnpm test:topics-evidence
pnpm test:chapter-scroll
pnpm test:spatial:accessibility
pnpm test:spatial:quality
pnpm verify:disclosures
git diff --check
```

### 公開時の GitHub Actions

`Deploy Site` は公開時に手動で実行します。公開する `main` のコミットをチェックアウトし、そのコミットで上の検証を通したうえで実行します。

```bash
gh workflow run deploy.yml --ref main -f source_sha="$(git rev-parse HEAD)"
```

ワークフローは `gh-pages` へ反映し、公開先とビルド内容の一致を検証します。

## Codex ルール

- `codex/rules/weekly-digest.rules`
  週次記事の作成、検証、ブランチ作成、push、Actions 確認、公開確認で使うコマンド prefix を許可する
- `codex/rules/safety.rules`
  `rm -rf`、`git reset`、`git clean`、`git commit --amend`、force push など週次運用で不要な破壊的操作を禁止する
- ルール追加・更新後は Codex を再起動する
- 動作確認には `codex execpolicy check --pretty --rules codex/rules/weekly-digest.rules --rules codex/rules/safety.rules -- <command>` を使う

## 執筆時に先に読むもの

- [guidelines/information-sourcing-policy.md](/Users/you/github/ymuichiro/auto-research-skill/guidelines/information-sourcing-policy.md)
- [guidelines/editorial-expression-guideline.md](/Users/you/github/ymuichiro/auto-research-skill/guidelines/editorial-expression-guideline.md)
- [guidelines/design-system.md](/Users/you/github/ymuichiro/auto-research-skill/guidelines/design-system.md)
- [.agents/skills/auto-research-digest-author/SKILL.md](/Users/you/github/ymuichiro/auto-research-skill/.agents/skills/auto-research-digest-author/SKILL.md)

## 公開フロー

1. 一次情報を収集し、公開根拠を確定する
2. `meta.json`、`body.ja.html`、`body.en.html` を更新する
3. [ローカル検証](#ローカル検証と公開)の結果を記録する
4. 公開する変更を `main` に反映し、[公開ワークフロー](#公開時の-github-actions)を実行する

## Custom Domain Cutover

1. 前日までに `research.notelligent.app` の DNS TTL を短縮する
2. GitHub Pages の custom domain を `research.notelligent.app` に設定する
3. DNS に `research.notelligent.app CNAME ymuichiro.github.io` を反映する
4. [公開ワークフロー](#公開時の-github-actions)で `main` の検証済みコミットを公開し、`gh-pages` の `CNAME` と SEO 系生成物を新ドメインに揃える
5. GitHub Pages の証明書発行後に `Enforce HTTPS` を有効化する
6. `https://research.notelligent.app/`、`/en/`、`/page/2/`（生成される場合）、代表記事、`/sitemap.xml`、`/robots.txt`、`/feed.xml`、`/en/feed.xml`、`/site.webmanifest` を確認する

ロールバック:

1. GitHub Pages の custom domain を外す
2. DNS の `research` CNAME を削除する
3. `SITE_URL` を旧 URL に戻した版を再 deploy する

## 補足

- shared design system に乗る前提なので、通常の記事追加で page-specific CSS は不要
- URL や公開根拠の監査は、記事更新時にも再実施する
