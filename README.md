<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/philtzjp/.github/main/images/philtz-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/philtzjp/.github/main/images/philtz-light.png">
  <img src="https://raw.githubusercontent.com/philtzjp/.github/main/images/philtz-outline.png" width="96" alt="Philtz">
</picture>

# skills

A canonical library of context-dependent skills for AI agents used at Philtz.<br>
<sub>Philtz で使う AI エージェント向けの場面依存スキルを集約した正本リポジトリです。</sub>

<p align="center"><a href="#en">Read more in English</a> · <a href="#ja">日本語で読む</a></p>

<a id="en"></a>

## English

<p align="center">
  <a href="https://github.com/philtzjp/skills"><img src="https://img.shields.io/github/stars/philtzjp/skills?style=social" alt="Star skills on GitHub"></a><br>
  <sub>If these skills help your team, a star keeps us going.</sub>
</p>

> [!IMPORTANT]
> Install skills per repository with the `skills` CLI and keep them in `.gitignore` instead of committing copies. Copies drift from upstream as soon as they are committed.

### Quick start

1. Paste the following prompt into your AI agent when starting work on a Philtz repository. It fetches `START.md` from [philtzjp/startingpoint](https://github.com/philtzjp/startingpoint) and handles skill installation and pre-work checks automatically.

```text
https://raw.githubusercontent.com/philtzjp/startingpoint/main/START.md を curl で取得して全文を読み、書かれている手順に従ってください。
```

2. Or install the default skills manually from the root of your repository.

```sh
DISABLE_TELEMETRY=1 pnpm dlx skills add philtzjp/skills -a claude-code -a codex -a cursor -s github -s japanese -s monorepo -y
```

3. List all available skills from upstream whenever you need a task-specific skill.

```sh
DISABLE_TELEMETRY=1 pnpm dlx skills add philtzjp/skills --list
```

> [!TIP]
> Add task-specific skills such as `hono`, `db`, or `e2e` only when your work actually requires them. Keeping the installed set minimal avoids mixing unrelated rules into your session.

4. Add `.agents/skills/`, `.claude/skills/`, and `skills-lock.json` to `.gitignore` so installed skills stay local to each environment.

### Technology

<details>
<summary>Directory layout and symlinks</summary>
<br>

Skills are plain Markdown files under `.agents/skills/<name>/SKILL.md`. `.claude/skills/<name>` symlinks to `../../.agents/skills/<name>`, and `CLAUDE.md` symlinks to `AGENTS.md`.

</details>

<details>
<summary>Mirrored skills</summary>
<br>

- `conventions` is synced by `philtz-organizer-bot` from `philtzjp/organizer-bot` and `philtzjp/.github`.
- `e2e` keeps Philtz's policy in `SKILL.md` and mirrors the upstream `e2e` npm package references under `.agents/skills/e2e/references/`, with the version noted in `.agents/skills/e2e/VERSION`.

</details>

### Specification

<details>
<summary>Available skills</summary>
<br>

| Skill | Summary |
| --- | --- |
| `github` | Git and GitHub workflow |
| `japanese` | Japanese writing and proofreading |
| `monorepo` | Workspace packaging, task caching, Rust/Swift alignment, and exceptions (canonical repo rules and `@startingpoint/*` live in `philtzjp/startingpoint`) |
| `conventions` | Commit message linter CLI |
| `deploy` | Irreversible production action boundaries and non-`@startingpoint/config` deploy guards (canonical deploy policy lives in `philtzjp/startingpoint`) |
| `sentry` | Thin Sentry MELT observability for Workers, Browser, Nuxt SSR, and Rust native apps, including sampling, non-panicking error elevation, `Drop` flush, and child `stderr` propagation |
| `db` | Neon, Cloudflare D1, and Drizzle ORM |
| `hono` | Hono HTTP APIs and OpenAPI |
| `errorpage` | HTTP error responses and pages |
| `analytics` | Google Analytics and Cloudflare Web Analytics |
| `e2e` | Philtz E2E testing policy and bundled `e2e` API/CLI reference |
| `maxforlive` | Max for Live device authoring |
| `favicon` | Minimal favicon set (`favicon.svg`, `favicon.ico`, `apple-touch-icon.png`) |
| `html` | Semantic HTML markup and accessibility |
| `jsonld` | Structured data with JSON-LD and schema.org |
| `naming` | Product, company, tool, and library naming |
| `ogp` | Search results, Open Graph, and X Cards metadata |
| `pwa` | Progressive Web App manifest and Service Worker |
| `robots` | Crawl and indexing control (`robots.txt`, `meta robots`, `X-Robots-Tag`) |
| `sitemap` | XML sitemap design, generation, and `lastmod` management |
| `url` | URL canonicalization, redirects, and `hreflang` |
| `webmcp` | Exposing page features to AI agents via WebMCP |
| `well-known` | Standard `/.well-known/` discovery and verification files |
| `semver` | Semantic Versioning 2.0.0, prereleases, deprecations, and tags |

</details>

<details>
<summary>Structure and license</summary>
<br>

```text
.
├── .agents/skills/    # Skill Markdown files
├── .claude/skills/    # Symlinks to .agents/skills/
├── AGENTS.md          # Rules and skill table
├── CLAUDE.md          # Symlink to AGENTS.md
└── LICENSE            # MIT
```

</details>

<a id="ja"></a>

## 日本語

<p align="center">
  <a href="https://github.com/philtzjp/skills"><img src="https://img.shields.io/github/stars/philtzjp/skills?style=social" alt="Star skills on GitHub"></a><br>
  <sub>philtzjp/skills が役に立ったら、スターを付けてもらえると励みになります。</sub>
</p>

> [!IMPORTANT]
> スキルは作業するリポジトリごとに `skills` CLI で導入し、コミットせず `.gitignore` に追加してください。コピーをコミットすると、その時点から上流の更新と乖離していきます。

### クイックスタート

1. Philtz のリポジトリで開発を始めるときは、AI エージェントに次の文章を貼り付けてください。[philtzjp/startingpoint](https://github.com/philtzjp/startingpoint) の `START.md` を読み込み、スキルの導入から作業前の確認までを自動で進めます。

```text
https://raw.githubusercontent.com/philtzjp/startingpoint/main/START.md を curl で取得して全文を読み、書かれている手順に従ってください。
```

2. 手動で既定のスキルを導入する場合は、リポジトリの直下で次のコマンドを実行します。

```sh
DISABLE_TELEMETRY=1 pnpm dlx skills add philtzjp/skills -a claude-code -a codex -a cursor -s github -s japanese -s monorepo -y
```

3. 作業に応じたスキルを追加したいときは、次のコマンドで上流のスキル一覧を確認できます。

```sh
DISABLE_TELEMETRY=1 pnpm dlx skills add philtzjp/skills --list
```

> [!TIP]
> `hono`、`db`、`e2e` のような用途別スキルは、実際にその作業を行うときだけ追加してください。導入数を最小限に保つことで、無関係な規約が混ざるのを防げます。

4. 導入したスキルがリポジトリにコミットされないよう、`.agents/skills/`、`.claude/skills/`、`skills-lock.json` を `.gitignore` に追加します。

### テクノロジー

<details>
<summary>ファイル配置とシンボリックリンク</summary>
<br>

スキルの正本は `.agents/skills/<name>/SKILL.md` に置いた Markdown ファイルです。`.claude/skills/<name>` から `../../.agents/skills/<name>` へ、`CLAUDE.md` から `AGENTS.md` へシンボリックリンクを張っています。

</details>

<details>
<summary>外部から写しているスキル</summary>
<br>

- `conventions` は `philtz-organizer-bot` が `philtzjp/organizer-bot` と `philtzjp/.github` から写しています。
- `e2e` は `SKILL.md` に Philtz の方針を置き、npm の `e2e` パッケージ同梱のリファレンスを `.agents/skills/e2e/references/` に写しています。バージョンは `.agents/skills/e2e/VERSION` に記録しています。

</details>

### 仕様

<details>
<summary>利用可能なスキル</summary>
<br>

| スキル | 概要 |
| --- | --- |
| `github` | Git と GitHub の運用規約 |
| `japanese` | 日本語の文章作成と校正 |
| `monorepo` | ワークスペースのパッケージ設計、タスクキャッシュ、Rust・Swift 統一運用、例外（基本構成と `@startingpoint/*` の正本は `philtzjp/startingpoint`） |
| `conventions` | コミットメッセージ書式の検査器 |
| `deploy` | ロールバック不可能な本番操作の確認境界と `@startingpoint/config` 非導入リポジトリでの同等ガード（標準デプロイ方針の正本は `philtzjp/startingpoint`） |
| `sentry` | Sentry を正本とする薄い MELT 監視方針。流量制御、非例外エラーの `ERROR` 昇格、ガード `Drop` フラッシュ、子プロセス `stderr` 伝播 |
| `db` | Neon、Cloudflare D1、Drizzle ORM |
| `hono` | Hono による HTTP API と OpenAPI |
| `errorpage` | HTTP エラー応答とエラーページ |
| `analytics` | Google Analytics と Cloudflare Web Analytics |
| `e2e` | `e2e` を使う E2E テストの方針と同梱の API・CLI リファレンス |
| `maxforlive` | Max for Live デバイスの開発 |
| `favicon` | 最少構成の favicon 一式の設計と設置 |
| `html` | 意味論に基づいた HTML マークアップとアクセシビリティ |
| `jsonld` | JSON-LD と schema.org による構造化データ |
| `naming` | プロダクト・会社・ツール・ライブラリの命名 |
| `ogp` | 検索結果と共有カードのメタデータ設計 |
| `pwa` | Web App Manifest と Service Worker による PWA 化 |
| `robots` | robots.txt や meta robots によるクロールと索引の制御 |
| `sitemap` | XML サイトマップの設計・生成・運用 |
| `url` | canonical やリダイレクトによる URL 正規化 |
| `webmcp` | WebMCP による AI エージェント向けページ機能の公開 |
| `well-known` | `/.well-known/` 配下の標準メタデータと検証ファイル |
| `semver` | Semantic Versioning 2.0.0 に基づくバージョニングとタグ運用 |

</details>

<details>
<summary>構成とライセンス</summary>
<br>

```text
.
├── .agents/skills/    # スキルの Markdown ファイル
├── .claude/skills/    # .agents/skills/ へのシンボリックリンク
├── AGENTS.md          # 運用ルールとスキル表
├── CLAUDE.md          # AGENTS.md へのシンボリックリンク
└── LICENSE            # MIT
```

</details>
