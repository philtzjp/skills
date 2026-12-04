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
DISABLE_TELEMETRY=1 pnpm dlx skills add philtzjp/skills -a claude-code -a codex -a cursor -s github -s japanese -s turborepo -y
```

3. List all available skills from upstream whenever you need a task-specific skill.

```sh
DISABLE_TELEMETRY=1 pnpm dlx skills add philtzjp/skills --list
```

> [!TIP]
> Add task-specific skills such as `hono`, `db`, or `e2etest` only when your work actually requires them. Keeping the installed set minimal avoids mixing unrelated rules into your session.

4. Add `.agents/skills/`, `.claude/skills/`, and `skills-lock.json` to `.gitignore` so installed skills stay local to each environment.

### Technology

<details>
<summary>One canonical source for multiple AI agents</summary>
<br>

Every skill lives under `.agents/skills/<name>/SKILL.md` as the single source of truth. `.claude/skills/<name>` points to `../../.agents/skills/<name>` via a relative symlink, and `CLAUDE.md` symlinks to `AGENTS.md`.

| Agent | Where it reads skills | Where it reads repository instructions |
| --- | --- | --- |
| Claude Code | `.claude/skills/<name>` | `CLAUDE.md` |
| Codex CLI | `.agents/skills/<name>` | `AGENTS.md` |
| Cursor | `.agents/skills/<name>` | `AGENTS.md` |
| GitHub Copilot | `.agents/skills/<name>` | `AGENTS.md` |

</details>

<details>
<summary>Context-dependent loading via frontmatter</summary>
<br>

Each `SKILL.md` defines `name` and `description` in YAML frontmatter. Agents inspect the `description` to load a skill only when the current task matches its trigger conditions, keeping the base context focused and concise.

</details>

<details>
<summary>Automated and external skill synchronization</summary>
<br>

Two skills are mirrored from upstream sources and should not be edited directly in this repository:

- `conventions` is synced automatically by `philtz-organizer-bot` from `philtzjp/organizer-bot` and `philtzjp/.github/conventions.yml`.
- `e2e` is copied from the bundled skill inside the `e2e` npm package, with the synced version recorded in `.agents/skills/e2e/VERSION`.

</details>

### Specification

<details>
<summary>Available skills</summary>
<br>

| Skill | Scope |
| --- | --- |
| `github` | Issue, branch, commit, PR, squash merge via `philtz-organizer-bot`, and release conventions |
| `japanese` | Natural Japanese writing, translation, and proofreading for responses, docs, commits, and UI copy |
| `turborepo` | Turborepo and pnpm monorepo structure, shared tsconfig, workspace dependencies, and `turbo.json` |
| `conventions` | Commit message linter CLI invoked by git `commit-msg` hooks |
| `db` | Database selection, Drizzle ORM schema and migrations for Neon and Cloudflare D1, and data migrations |
| `hono` | HTTP API design with Hono, `@hono/zod-openapi`, RFC 9457 errors, auth, health checks, and `@hono/mcp` |
| `errorpage` | HTTP error responses, 404/410/301 selection, content negotiation, and Problem Details |
| `analytics` | Google Analytics with Consent Mode, cookie banners, and Cloudflare Web Analytics |
| `e2etest` | Philtz guidelines for writing and running web and mobile E2E tests with `e2e` |
| `e2e` | Upstream API and CLI reference bundled with the `e2e` test runner |
| `m4l-project` | Max for Live device authoring, `.maxpat` / `.amxd` generation, UI, installation, and release packaging |

</details>

<details>
<summary>Repository structure</summary>
<br>

```text
.
├── .agents/
│   └── skills/        # Canonical skill definitions (<name>/SKILL.md)
├── .claude/
│   └── skills/        # Relative symlinks to ../../.agents/skills/<name>
├── AGENTS.md          # Repository rules, skill table, and signature conventions
├── CLAUDE.md          # Symlink to AGENTS.md
├── LICENSE
├── README.md
└── .gitignore
```

</details>

<details>
<summary>License and links</summary>
<br>

| Item | Value |
| --- | --- |
| License | [MIT](./LICENSE) |
| Official Website | https://philtz.com |
| Starting point | https://github.com/philtzjp/startingpoint |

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
DISABLE_TELEMETRY=1 pnpm dlx skills add philtzjp/skills -a claude-code -a codex -a cursor -s github -s japanese -s turborepo -y
```

3. 作業に応じたスキルを追加したいときは、次のコマンドで上流のスキル一覧を確認できます。

```sh
DISABLE_TELEMETRY=1 pnpm dlx skills add philtzjp/skills --list
```

> [!TIP]
> `hono`、`db`、`e2etest` のような用途別スキルは、実際にその作業を行うときだけ追加してください。導入数を最小限に保つことで、無関係な規約が混ざるのを防げます。

4. 導入したスキルがリポジトリにコミットされないよう、`.agents/skills/`、`.claude/skills/`、`skills-lock.json` を `.gitignore` に追加します。

### テクノロジー

<details>
<summary>複数の AI エージェントで正本を共有します</summary>
<br>

すべてのスキルは `.agents/skills/<name>/SKILL.md` を正本として管理しています。`.claude/skills/<name>` から `../../.agents/skills/<name>` へ相対シンボリックリンクを張り、`CLAUDE.md` も `AGENTS.md` へのシンボリックリンクにしています。

| エージェント | スキルの参照先 | リポジトリ指示の参照先 |
| --- | --- | --- |
| Claude Code | `.claude/skills/<name>` | `CLAUDE.md` |
| Codex CLI | `.agents/skills/<name>` | `AGENTS.md` |
| Cursor | `.agents/skills/<name>` | `AGENTS.md` |
| GitHub Copilot | `.agents/skills/<name>` | `AGENTS.md` |

</details>

<details>
<summary>frontmatter で必要な場面だけ読み込みます</summary>
<br>

各 `SKILL.md` の YAML frontmatter に `name` と `description` を定義しています。エージェントは `description` を参照して該当する作業のときだけスキルを読み込むため、不要な規約でコンテキストを圧迫しません。

</details>

<details>
<summary>外部の正本から自動で同期します</summary>
<br>

次の 2 つのスキルは外部の正本から写しているため、本リポジトリでは直接編集しません。

- `conventions` は `philtz-organizer-bot` が `philtzjp/organizer-bot` と `philtzjp/.github` の `conventions.yml` から自動で同期します。
- `e2e` は npm の `e2e` パッケージに同梱されたスキルを写しています。同期したバージョンは `.agents/skills/e2e/VERSION` に記録しています。

</details>

### 仕様

<details>
<summary>利用可能なスキル</summary>
<br>

| スキル | 対象領域 |
| --- | --- |
| `github` | Issue 起票、ブランチ、コミット、PR、`philtz-organizer-bot` による squash マージ、リリースの規約 |
| `japanese` | 日本語での応答、翻訳、校正、コミットメッセージ、ドキュメント、UI 文言の作成指針 |
| `turborepo` | Turborepo と pnpm によるモノレポ構成、共有 tsconfig、ワークスペース依存、`turbo.json` |
| `conventions` | git の `commit-msg` hook から呼び出すコミットメッセージ書式の検査器 |
| `db` | Neon と Cloudflare D1 のデータベース選定、Drizzle ORM のスキーマ、マイグレーション、データ移行 |
| `hono` | Hono による HTTP API 設計、`@hono/zod-openapi`、RFC 9457 エラー、認証、ヘルスチェック、`@hono/mcp` |
| `errorpage` | エラー応答、404 と 410 と 301 の使い分け、コンテントネゴシエーション、Problem Details |
| `analytics` | Google Analytics と Consent Mode、Cookie バナー、Cloudflare Web Analytics の実装 |
| `e2etest` | `e2e` を使った Web とモバイルの E2E テスト作成および実行における Philtz の方針 |
| `e2e` | `e2e` パッケージに同梱された API と CLI のリファレンス |
| `m4l-project` | Max for Live デバイスの開発、`.maxpat` と `.amxd` の生成、UI 設計、インストール、リリース梱包 |

</details>

<details>
<summary>リポジトリ構成</summary>
<br>

```text
.
├── .agents/
│   └── skills/        # スキル定義の正本（<name>/SKILL.md）
├── .claude/
│   └── skills/        # ../../.agents/skills/<name> への相対シンボリックリンク
├── AGENTS.md          # リポジトリ運用ルール、スキル表、署名規約
├── CLAUDE.md          # AGENTS.md へのシンボリックリンク
├── LICENSE
├── README.md
└── .gitignore
```

</details>

<details>
<summary>ライセンスとリンク</summary>
<br>

| 項目 | 値 |
| --- | --- |
| ライセンス | [MIT](./LICENSE) |
| 公式サイト | https://philtz.com |
| スターティングポイント | https://github.com/philtzjp/startingpoint |

</details>
