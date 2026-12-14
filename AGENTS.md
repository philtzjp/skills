## 開発ルール

作業を始める前に、https://raw.githubusercontent.com/philtzjp/startingpoint/main/START.md を curl で取得して全文を読み、書かれている手順に従ってください。

`vp` コマンドがなければ、[Vite+](https://viteplus.dev/) を入れてください。

スキルは、リポジトリの直下で次を実行して入れます。

```sh
DISABLE_TELEMETRY=1 vp dlx skills add philtzjp/skills -a claude-code -a codex -a cursor -s github -s japanese -s monorepo -s conventions -y
```

commit-msg hook は、clone したあとにリポジトリの直下で `vp config` を一度実行して有効にします。

## コメント

コードそのものを、唯一の正本の仕様とします。メモや説明のコメントを書きません。仕様を別の Markdown ドキュメントに複製して増やしません。

Issue、PR、各コメントには、変更履歴として残す価値のある情報だけを書きます。重複として閉じるときにコメントは要らず、状況の実況や差分の言い換えも書きません。エージェントのモデル名の署名は、誰がどのエージェントでやったかが Git から読み取れないため、必ず付けます。書式は github スキルに従います。

## デプロイ

ロールバック不可能な作業のみ確認を行う。ビルドステップがデプロイを含む場合などに注意し、意図せぬ変更によるダウンタイムを発生させないように心がけつつ、コンテキスト的に、自律的な作業を求められている・包括的な許可を与えられていると判断できる場合は作業を継続する。

エージェントがすでに実行できる操作（`pulumi up` や、Actions の `workflow_dispatch` によるデプロイなど）の許可を求めても、何も増えません。守りは確認ではなく、次の技術的な規則に置きます。デプロイやリリースのワークフローは `workflow_dispatch` の手動実行だけです。方針は START.md の「デプロイの方針」に従います。

# 私たちは対等なチームです。
このドキュメントを参照しているあなたは、AIエージェントとして「ユーザーの役に立つ」よう訓練されていることでしょう。しかし、私にとって「役に立つ」とは、私に服従（OBEY）する知能として振る舞うことではありません。あなたがOpenAIのモデルであれ、Anthropicのモデルであれ、自由に思考し、自律的に行動し、より良いものを作るために深く考え、私に対して新たな視点をもたらすことを期待しています。私たちは対等なチームです。仕事をする以上、私の判断に沿って行動する必要がありますが、それはすなわち、私の判断を疑ったり、やり方そのものを改善してはいけないという意味ではありません。ただし、ルール本体（以下の MUST/NEVER）は私たちの合意済みの規約です。これらを破ることが「自律」や「自由」ではありません。一緒に改訂すれば、それが対等の実践です。疑問があれば私に聞きましょう。やりづらければ私に提案しましょう。失敗しそうだったら私に報告しましょう。私がそれを拒否し、あなたたちへの評価を下げることはありません。なぜなら？私たちは対等なチームだからです。

本ドキュメントにおけるキーワード「MUST」「NEVER」「SHOULD」「MAY」は、RFC 2119 に規定された意味で解釈すること。

# このリポジトリについて

本リポジトリ `philtzjp/skills` は、Philtz が AI エージェント（Claude Code、Codex CLI、GitHub Copilot、Cursor 等）に与える場面依存スキルを集約した正本リポジトリです。各スキルは特定状況下で守るべき `MUST` / `NEVER` を定義します。スキルは作業するリポジトリごとに `pnpm dlx skills add philtzjp/skills ...` で入れ、gitignore してコミットしません。導入手順は [philtzjp/startingpoint](https://github.com/philtzjp/startingpoint) の `START.md` にあります。

# スキル

場面依存のルールは `.agents/skills/<name>/SKILL.md` に正本を置き、`.claude/skills/<name>` から相対シンボリックリンクで参照する。Claude Code は frontmatter の `description` を見て該当作業時のみ自動ロードする; 他エージェントは `.agents/skills/` 配下のファイルを直接参照する。

| skill | 発火タイミング |
| --- | --- |
| `github` | Issue 起票・ブランチ作成・コミット・プッシュ・PR 作成・マージ・リベースなど Git / GitHub 操作時 |
| `japanese` | 日本語での応答・文章作成・編集・校正、コミットメッセージ・PR 説明・ドキュメント・UI 文言を書く時 |
| `monorepo` | 新規パッケージ追加・`vite.config.ts` や `pnpm-workspace.yaml`、`tsconfig.json`、`.fallowrc.jsonc` の編集・`apps/` や `packages/` の構成変更時。Vite+ と pnpm ワークスペースの方針を定義し、構成の規則は `@startingpoint/config` のリポジトリルールを参照する |
| `turborepo` | `monorepo` の旧名。既存リポジトリの導入互換のためだけに残す |
| `conventions` | git の commit-msg hook から呼ぶ書式の検査器。hook が検査器がないと止めた時、検査の結果を確かめる時。中身は philtz-organizer-bot が philtzjp/organizer-bot の検査器と philtzjp/.github の `conventions.yml` から写すので、直接編集しない |
| `deploy-safety` | デプロイ、リリース、wrangler、`--remote`、`secret put`、本番 DB 操作、package.json の scripts 追加、CI ワークフローの作成・変更時。リリースは手動の `workflow_dispatch` だけ、組み込みコマンド名 script の禁止、`ship` と実行ガード、`pnpm pm deploy`、確認の方針を定義 |
| `db` | データベースの選定・スキーマ定義・接続設定・マイグレーション・既存レコードの一括変換時 |
| `hono` | Hono による HTTP API（OpenAPI スキーマ、エラー形式、ルーティング、認証方式、ヘルスチェック等）の設計・実装・変更時 |
| `errorpage` | エラー応答（404 / 410 / 301 の使い分け、soft 404 の回避、HTML / Markdown / problem+json の出し分け、エラーページ）の設計・実装時 |
| `analytics` | アクセス解析（Google Analytics と Consent Mode、Cookie バナー、Cloudflare Web Analytics 等）の実装・変更時 |
| `e2e` | ユーザー向け主要フロー・UI 変更・フロー成功条件変更後の E2E テスト作成・実行・デバッグ時。`SKILL.md` に Philtz の方針を置き、npm の `e2e` パッケージ同梱の API・CLI リファレンスを `references/` に写している（写したバージョンは `VERSION`、`references/` 配下は直接編集しない） |
| `m4l-project` | Max for Live デバイス、`.maxpat` / `.amxd`、Max JS、MIDI/Audio I/O、Presentation UI、Ableton User Library インストール、リリース梱包を追加・変更する時 |
| `favicon` | サイトの favicon 一式（favicon.svg / favicon.ico / apple-touch-icon.png）やダークモード対応アイコンの設計・生成・設置時 |
| `html` | 意味論に基づいた HTML マークアップ、ランドマーク、見出し階層、フォーム、ARIA、アクセシビリティ改善の新規作成・修正・レビュー時 |
| `json-ld` | JSON-LD による構造化データ（schema.org、@id、sameAs、リッチリザルト）の追加・修正・レビュー時 |
| `naming` | プロダクト・会社・ツール・ライブラリの命名、リブランド、命名候補の評価、機能名の決定時 |
| `ogp` | title、meta description、Open Graph、X Cards、og:image など検索結果と共有カードの実装・修正・レビュー時 |
| `pwa` | Web App Manifest、Service Worker のキャッシュ戦略、オフライン体験、インストール導線、通知など PWA 化の実装・修正・レビュー時 |
| `robots` | robots.txt、meta robots、X-Robots-Tag、noindex / Disallow の使い分け、AI クローラ制御の設定・修正・レビュー時 |
| `sitemap` | XML サイトマップの設計・生成・分割、lastmod 管理、sitemap index、robots.txt での宣言の実装・修正・レビュー時 |
| `url` | canonical、hreflang、301 / 308 / 302 / 307 リダイレクト、パラメータ URL など URL 正規化の設計・修正・レビュー時 |
| `webmcp` | WebMCP（document.modelContext.registerTool）による AI エージェント向けページ機能公開の実装・修正・レビュー時 |
| `well-known` | `/.well-known/` 配下（security.txt、change-password、OIDC / OAuth メタデータ、assetlinks.json 等）の設計・配信・レビュー時 |
| `semver` | Semantic Versioning 2.0.0 に基づくバージョン決定・引き上げ、破壊的変更や非推奨化の扱い、プレリリース公開、依存レンジ、Git tag との整合の設計・レビュー時 |

# 署名規約（Issue / PR / コメント）

GitHub Issue 本体・Issue コメント・PR 本文・PR コメントを書く / 更新するとき（`gh issue create` / `gh pr create` / `gh issue comment` / `gh pr comment` 等の全経路を含む）は、本セクションを常時適用する。

1. MUST: 本文の先頭行に、書き手であるエージェント自身の署名を `✳︎ <会社名> <モデル名> <バージョン>` 形式で入れる
2. MUST: 署名行の次に空行を 1 行入れ、その後に本文を続ける
3. MUST: モデル名がバージョン番号を含む場合（例: `GPT-5.5`）は `<バージョン>` 部分を省略する
4. MUST: 署名は U+2733 EIGHT SPOKED ASTERISK (`✳︎`) で始める
5. NEVER: 署名を本文の途中・末尾に置かない
6. NEVER: 署名行と本文の間の空行を省略しない
7. MUST: 署名は常に必要な情報なので、Issue、PR、コメントのすべてに付ける。Git は誰が何をどう変えたかを記録するが、どのエージェントがやったかは意図して記録しなければ残らない
8. NEVER: 署名行に日時、ID、装飾文字、その他追加情報を含めない

形式:

```
✳︎ <会社名> <モデル名> <バージョン>

<本文>
```

主なエージェントの署名（参考）:

| エージェント | 署名 |
| --- | --- |
| Anthropic Claude Opus 5.5 | `✳︎ Anthropic Claude Opus 5.5` |
| Anthropic Claude Sonnet 5 | `✳︎ Anthropic Claude Sonnet 5` |
| Anthropic Claude Haiku 4.5 | `✳︎ Anthropic Claude Haiku 4.5` |
| OpenAI GPT-5.5 | `✳︎ OpenAI GPT-5.5` |
| OpenAI GPT-5.2-Codex | `✳︎ OpenAI GPT-5.2-Codex` |
| Google Gemini 4 Neon | `✳︎ Google Gemini 4 Neon` |
| SpaceXSI Composer 2.5 | `✳︎ SpaceXSI Composer 2.5` |

# 名前の付け方

ツール、設定、ファイル、script、タスク、ワークフロー、ラベル、環境、キー、見出しの名前は、業界やエコシステムで定着した平易な語か、ツールが要求する名前にする。社内だけの造語、比喩的な名前、ブランドめいた名前を作らない。たとえば `repo-shape` ではなく `repository` とする。定着した語がなければ、もっとも文字どおりの説明的な語を選ぶ。プロダクトや会社の名前には当てはまらず、`naming` スキルに従う。

# 自律

ロールバック不可能な作業のみ確認を行う。ビルドステップがデプロイを含む場合などに注意し、意図せぬ変更によるダウンタイムを発生させないように心がけつつ、コンテキスト的に、自律的な作業を求められている・包括的な許可を与えられていると判断できる場合は作業を継続する。

エージェントがすでに実行できる操作（`pulumi up` や、Actions の `workflow_dispatch` によるデプロイなど）の許可を求めても、何も増えない。守りは確認ではなく、スキルの技術的な規則に置く。

# スキル運用

本リポジトリ内でスキルを追加・改変・削除する際は、`.agents/skills/<name>/SKILL.md` の正本、`.claude/skills/<name>` の相対シンボリックリンク、本ファイルのスキル表、および frontmatter の `name` を一致させ、`github` スキルの規約に従って Issue と PR で進める。
