---
name: turborepo
description: Vite+ と pnpm ワークスペースで Philtz のリポジトリを構成し運用する。vp run・vp check・vp test、fallow、apps と packages の分離、@<repo>/<pkg> スコープ、workspace:* による内部依存、@startingpoint/config と @startingpoint/runtime の .tgz 配布、vite.config.ts のタスク定義と staged、.vite-hooks、Rust と Swift リポジトリでの統一運用、pulumi と Nuxt の例外。新規パッケージ追加、vite.config.ts や pnpm-workspace.yaml や tsconfig.json や .fallowrc.jsonc の編集、apps や packages の構成変更を行うときに使う。
---

# turborepo

スキル名は既存リポジトリの `-s turborepo` による導入と互換性を保つため `turborepo` を維持する。実運用の標準は Vite+ と pnpm ワークスペースであり、Turborepo と `turbo.json` は使わない。

## 方針

各リポジトリは単一のモノレポへ統合せず、独立したまま同じ構成とツールへ揃える。パッケージマネージャーは pnpm に統一し、ロックファイルは `pnpm-lock.yaml` だけをコミットする。

ツールと実行環境の標準は次のとおりとする。

- タスク実行は `vp run` を使う。`turbo` は使わない。
- 整形、lint、型検査は `vp check` を使う。中身は Oxfmt、oxlint、TypeScript 7 とし、`tsc --noEmit` は使わない。
- 未使用コード、未使用依存、重複、複雑さ、セキュリティの検査は `fallow` を使う。Knip は使わない。
- 単体テストは `vp test` を標準とし、Vitest を使う。新規テストは `vp test` で書き、既存の `node --test` は段階的に移行する。仕様に照らしたテストはロジックが重いパッケージに限り TanStack Oracles を試してよいが、標準にはしない。
- 本番デプロイは CI だけで行い、ローカルでは行わない。`wrangler` を直接呼ばず、アプリ配下の `ship` タスクに閉じ込める。`ship` を呼ぶワークフローは `workflow_dispatch` だけで起動する。`ship` は `GITHUB_ACTIONS=true` と対象のトークン（`CLOUDFLARE_API_TOKEN` など）がなければ終了するガードを付ける。Cloudflare Vite plugin v2 が安定したら、中身を `cf deploy --prebuilt` へ切り替える。詳細は `deploy-safety` スキルに従う。ローカル開発は `wrangler dev` ではなく `@cloudflare/vite-plugin` と `vp dev` を使う。
- 実行環境は Node 26 の `>=26.13.1`、pnpm 12 の最新基準バージョン、TypeScript 7 とする。ルートの `package.json` で `engines`、`devEngines`、`type: "module"`、`scripts` を揃える。
- git hook は `.vite-hooks/` と `vite.config.ts` の `staged` に統一する。`lefthook.yaml` と `.githooks/` は廃止する。
- エージェント向け規約は `AGENTS.md` だけを置き、`CLAUDE.md` のシンボリックリンクは作らない。Bedrock、Vertex、Foundry 経由の Claude Code を使う環境があるリポジトリだけ例外とする。
- オープンソースのリポジトリでは、コードとコミットする設定ファイルに philtzjp 固有の値を入れない。

Vite+ は更新が速いため、設定キーや CLI オプションに迷ったら記憶に頼らず公式ドキュメントを引く。

- Vite+ ガイド https://viteplus.dev/guide/
- パッケージ管理 https://viteplus.dev/guide/package-management/

## 標準構成

TypeScript リポジトリの標準構成は次のとおりとする。

```text
package.json              # engines、devEngines、type: module、scripts を揃える
vite.config.ts            # defineConfig(philtz({ ... })) とリポジトリ固有の上書き
tsconfig.json             # extends "@startingpoint/config/tsconfig"
.fallowrc.jsonc           # extends "npm:@startingpoint/config/fallow" と固有設定
.gitignore                # 共通テンプレートから生成する
pnpm-workspace.yaml       # apps/* と packages/* だけ。allowBuilds はリポジトリごと
AGENTS.md                 # START.md の案内とスキル導入手順。CLAUDE.md は作らない
.vite-hooks/              # commit-msg や pre-commit の hook
.github/workflows/ci.yml  # philtzjp/.github の Reusable Workflow を呼ぶ。actions は SHA で固定する
apps/<name>/              # デプロイ可能なアプリ。タスクは dev、build、test と CI 専用の ship に揃える
packages/<name>/          # リポジトリ内の共有ライブラリ
```

- ワークスペース構成は `pnpm-workspace.yaml` で定義し、`apps/*` と `packages/*` だけを列挙する。`allowBuilds` はリポジトリごとに必要なものだけ宣言する。
- `apps/` と `packages/` の分離を維持する。デプロイ可能なアプリを `packages/` に置かず、共有ライブラリを `apps/` に置かない。
- ネストしたパッケージを作らない。
- ルートに `vp run verify` を置き、ローカルと CI の共通の検証入口にする。

## パッケージ命名と設定

- パッケージ名は `@<repo>/<pkg>` のスコープ付きにする。従来の `@<org>/` プレフィックスは使わない。たとえば `healthmcp` リポジトリの `apps/api` は `@healthmcp/api`、`packages/core` は `@healthmcp/core` とする。
- リポジトリ内の内部パッケージには `"private": true` を設定する。
- 各 `package.json` に `exports` を定義し、`main` より `exports` を優先する。
- 同じリポジトリ内のパッケージ間依存は `workspace:*` プロトコルで参照する。
- 別リポジトリから `.tgz` や git 参照で取得される共有パッケージには `workspace:*` 依存を残さない。pnpm が別リポジトリからのインストール時に `workspace:*` を解決できないためである。

## 共有パッケージ

組織で共有する設定とランタイム部品は `philtzjp/startingpoint` の `packages/` に置き、npm へは公開せず GitHub Releases に添付した `pnpm pack` 生成の `.tgz` をバージョン固定の URL で参照する。公開リポジトリのリリース資産なので、オープンソースのリポジトリも認証なしでインストールできる。

```json
{
  "devDependencies": {
    "@startingpoint/config": "https://github.com/philtzjp/startingpoint/releases/download/v1.0.0/startingpoint-config-1.0.0.tgz"
  },
  "dependencies": {
    "@startingpoint/runtime": "https://github.com/philtzjp/startingpoint/releases/download/v1.0.0/startingpoint-runtime-1.0.0.tgz"
  }
}
```

### `@startingpoint/config`

`vite.config.ts` の preset、共有 `tsconfig`、共有 `fallow` 設定を提供する。各リポジトリに `packages/tsconfig/` を複製しない。

- `vite.config.ts` は `defineConfig(philtz({ ... }))` を土台にし、リポジトリ固有の設定だけを上書きする。
- `tsconfig.json` は `"@startingpoint/config/tsconfig"` を継承する。
- `.fallowrc.jsonc` は `"npm:@startingpoint/config/fallow"` を継承する。`fallow` の `extends` はオブジェクトをディープマージするが、配列は子設定で親を丸ごと置換する。固有の `ignoreDependencies`、`ignorePatterns`、`framework` を書くときは、親の要素が失われないように明示的に含める。

### `@startingpoint/runtime`

`./log`、`./error`、`./env` をサブパス export で 1 パッケージに統合し、内部を相対 import で完結させている。監視ベンダーの SDK に依存しない純粋な TypeScript パッケージであり、外部送信の環境変数がなければ標準出力だけで動く。

- ログ、エラー、環境変数の処理は `@startingpoint/runtime` を使い、各リポジトリや呼び出し側で再実装しない。
- リポジトリ固有の責務である `db` や `prompt` などは `packages/<name>/` に切り出す。
- ログは OpenTelemetry の規約に合う JSON 1 行で出力し、`env` が秘密として宣言した値そのものを伏せる。
- エラーは `AppError` で `code`、`status`、`cause` の連鎖、`context` を保持し、処理の入口で 1 回だけ構造化ログへ書く。HTTP の応答は RFC 9457 に従い、`instance` に `request.id` を入れる。
- Workers では `@sentry/cloudflare` を入れず、Cloudflare 公式の Observability と OTLP Destination を使って Sentry へ送る。Destination 名はデプロイ時に環境変数から注入し、コミットする `wrangler.jsonc` に組織固有の値を書かない。Fly と Node は OTLP で送り、ブラウザ側の Nuxt だけ `@sentry/nuxt` を使う。

## package.json の生成と依存管理

`package.json` をゼロから手書きしない。ルート、`apps/*`、`packages/*` のいずれでもコマンドで生成する。

```sh
pnpm init                     # package.json を生成する
pnpm create <template>        # フレームワークの scaffolder を使う
```

依存関係の追加、更新、削除はコマンドで行う。

```sh
vp add -D -w https://github.com/philtzjp/startingpoint/releases/download/v1.0.0/startingpoint-config-1.0.0.tgz
vp add --filter @<repo>/api zod                               # 特定パッケージの外部依存
vp add --filter @<repo>/api --workspace @<repo>/core          # 内部依存を workspace:* で解決
vp update --filter @<repo>/api
vp remove --filter @<repo>/api zod
```

- ルート以外を対象にするときは `--filter` でパッケージを指定する。
- ワークスペース内部依存には `--workspace` を併用する。
- `dependencies`、`devDependencies`、`peerDependencies` を原則として直接編集しない。URL 固定の `.tgz` をバージョン更新したときは、必ず `vp install` を実行して `pnpm-lock.yaml` を同期する。
- コマンドで設定できないフィールドである `@<repo>/<pkg>` 形式の `name`、`private`、`type`、`engines`、`devEngines`、`exports`、`scripts` だけ、生成済みの `package.json` に最小限の編集を加える。

## タスク定義とキャッシュ

タスクの依存関係とキャッシュ設定は `vite.config.ts` に書く。`turbo.json` は作らない。

- アプリ配下のタスクは `dev`、`build`、`test` と、CI 専用の `ship` に揃える。
- script 名に `deploy`、`clean`、`setup`、`rebuild`、`tasks`、`publish`、`pack`、`install` など pnpm の組み込みコマンド名を使わない。pnpm 11.0 以上（12.6 以降も同様）は同名の script を組み込みコマンドより優先して実行するため、`pnpm --filter X deploy <dir>` が本番デプロイを起動しうる。
- 本番用の `ship` はアプリ配下だけに置き、ルートには置かない。`GITHUB_ACTIONS=true` と対象のトークンがなければ即座に終了するガードを付ける。
- デプロイのワークフローは `workflow_dispatch` だけで起動し、`push`、`schedule` などの自動トリガーを置かない。main への push でデプロイしない。デプロイはマージで自動では走らず、手動の `workflow_dispatch` で行う。
- pnpm の組み込みコマンドは `pnpm pm deploy` のように `pm` を付けて明示する。
- ルートに `verify` タスクを定義し、整形、lint、型検査、未使用コード検査、テストを一括実行できるようにする。
- `dev` のような常駐タスクや、ツールチェーン自身のインクリメンタルキャッシュを持つビルドタスクは `cache: false` にする。
- ビルド結果に影響する環境変数は明示し、環境の違いでキャッシュが誤って当たる状態を防ぐ。
- コミット前検査は `vite.config.ts` の `staged` と `.vite-hooks/` に統一する。

## Rust と Swift リポジトリの統一運用

TypeScript 以外が中心の Rust リポジトリと Swift リポジトリでも、`pnpm-workspace.yaml` や TypeScript 補助ツールを含む対象リポジトリでは操作面を `vp`、`.vite-hooks/`、`vite.config.ts` の `staged`、`vp run verify`、`.github` の言語別 Reusable CI に揃える。

### Rust リポジトリ

対象例は `WRAC`、`notarium`、`koetakt` である。

- `rust-toolchain.toml`、`rustfmt.toml`、`[workspace.lints]`、`cargo clippy`、`cargo test` を整備し、`vp run verify` に束ねる。
- Cargo 自身のインクリメンタルビルドと二重キャッシュになるため、Rust のビルドタスクは `cache: false` にする。
- 共有する crate は各リポジトリへコピーせず 1 か所にまとめ、Cargo 標準の git タグ依存で参照する。
- ログは `tracing` を使い、項目名を TypeScript と揃える。

### Swift リポジトリ

対象例は `muonstream`、`skrivt`、`slotlight` である。

- テスト可能なロジックは Swift Package の `*Kit` へ分離する。
- Apple 公式の `swift format` と `swift test` を `vp run verify` に束ねる。
- `xcodebuild` を使うビルドタスクは `cache: false` にする。
- ディレクトリ名は `apps/macos` のように小文字へ揃える。
- 重複する Xcode Cloud と TestFlight の workflow は `philtzjp/.github` の Reusable Workflow に統合する。

## 例外

次のリポジトリとフレームワークは標準構成の例外として扱う。

- `philtzjp/pulumi` は `stacks/` 構成と TypeScript 6 を維持する。`@pulumi/pulumi` が対応するまで TypeScript 7 一律化の対象外とする。
- Vue と Nuxt のアプリは `vp check` に加えて `nuxt typecheck` と `vue-tsc` を併用する。単体リポジトリも npm ではなく pnpm に移行し、`apps/web` の構成へ揃える。
- Bedrock、Vertex、Foundry 経由の Claude Code を使うメンバーがいるリポジトリに限り、`CLAUDE.md` から `AGENTS.md` へのシンボリックリンクを残してよい。
- 既存の `node --test` は新規テストを `vp test` で書きつつ、別作業として段階的に移行する。

## 確定前に確認する

- `pnpm-lock.yaml` 以外のロックファイルである `package-lock.json` や `yarn.lock` が混ざっていないか。
- `turbo.json` や `lefthook.yaml` や `.githooks/` が残っていないか。
- デプロイ可能なアプリが `packages/` に、共有ライブラリが `apps/` に入っていないか。
- パッケージ名が `@<repo>/<pkg>` になっているか。古い `@<org>/` が残っていないか。
- 内部パッケージが `"private": true` と `exports` を持ち、リポジトリ内依存が `workspace:*` になっているか。
- デプロイのワークフローが `workflow_dispatch` だけで起動しているか。
- `deploy` など組み込みコマンド名の script がなく、`ship` がアプリ配下だけにあり、ガードが付いているか。
- 共有設定が `@startingpoint/config` を継承し、`.fallowrc.jsonc` の配列設定で親の要素が欠けていないか。
- ログ、エラー、環境変数に `@startingpoint/runtime` を使い、呼び出し側で再実装していないか。
- `.vite-hooks/` と `vite.config.ts` の `staged` に統一されているか。
- `AGENTS.md` 単独運用になっており、例外以外で `CLAUDE.md` を作っていないか。
- Rust のビルドタスクと Swift の `xcodebuild` タスクが `cache: false` になっているか。
- `pulumi` の `stacks/` と TypeScript 6、Vue と Nuxt の `nuxt typecheck` 併用といった例外を壊していないか。
- オープンソースのリポジトリに philtzjp 固有の値を書き込んでいないか。
- `vp run verify` が通るか。
