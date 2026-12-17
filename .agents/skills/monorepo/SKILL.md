---
name: monorepo
description: Vite+ と pnpm ワークスペースで Philtz のリポジトリを構成し運用する。リポジトリルールと `.github/repository.yml`、script 名、依存の完全固定、ファイル名、`CLAUDE.md` と README の扱い、リリースの手動実行。vp run・vp check・vp test、fallow、apps と packages の分離、@<repo>/<pkg> スコープ、workspace:* による内部依存、@startingpoint/config と @startingpoint/runtime の .tgz 配布、vite.config.ts のタスク定義と staged、.vite-hooks、Rust と Swift リポジトリでの統一運用、pulumi と Nuxt の例外。新規パッケージ追加、vite.config.ts や pnpm-workspace.yaml や tsconfig.json や .fallowrc.jsonc の編集、apps や packages の構成変更を行うときに使う。
---

# monorepo

標準は Vite+ と pnpm ワークスペースであり、Turborepo と `turbo.json` は使わない。

## リポジトリルール

ワークスペースのカテゴリと glob、ルートとアプリの script 名の許可リスト、禁止する script 名、ファイル名、依存の固定、`CLAUDE.md` と README などの構成の規則は `@startingpoint/config` のリポジトリルールを正本とし、検査もそこで行う。このスキルに一覧を複製しない。リポジトリ固有の例外は理由を添えて `.github/repository.yml` に宣言する。

## 方針

各リポジトリは単一のモノレポへ統合せず、独立したまま同じ構成とツールへ揃える。パッケージマネージャーは pnpm に統一し、ロックファイルは `pnpm-lock.yaml` だけをコミットする。

ツールと実行環境の標準は次のとおりとする。

- タスク実行は `vp run` を使う。`turbo` は使わない。
- 整形、lint、型検査は `vp check` を使う。中身は Oxfmt、oxlint、TypeScript 7 とし、`tsc --noEmit` は使わない。
- 未使用コード、未使用依存、重複、複雑さ、セキュリティの検査は `fallow` を使う。Knip は使わない。
- 単体テストは `vp test` を標準とし、Vitest を使う。新規テストは `vp test` で書き、既存の `node --test` は段階的に移行する。仕様に照らしたテストはロジックが重いパッケージに限り TanStack Oracles を試してよいが、標準にはしない。
- 本番デプロイは CI だけで行い、ローカルでは行わない。`wrangler` を直接呼ばず、アプリ配下の `deploy:production` タスクに閉じ込める。`deploy:production` を呼ぶワークフローは `workflow_dispatch` だけで起動する。`deploy:production` は `GITHUB_ACTIONS=true` と対象のトークン（`CLOUDFLARE_API_TOKEN` など）がなければ終了するガードを付ける。Cloudflare Vite plugin v2 が安定したら、中身を `cf deploy --prebuilt` へ切り替える。詳細は `deploy-safety` スキルに従う。ローカル開発は `wrangler dev` ではなく `@cloudflare/vite-plugin` と `vp dev` を使う。
- 実行環境は Node 26 の `>=26.13.1`、pnpm 12 の最新基準バージョン、TypeScript 7 とする。ルートの `package.json` で `engines`、`devEngines`、`type: "module"`、`scripts` を揃える。
- git hook は `.vite-hooks/` と `vite.config.ts` の `staged` に統一する。`lefthook.yaml` と `.githooks/` は廃止する。
- エージェント向け規約は `AGENTS.md` だけを置き、`CLAUDE.md` は作らない。
- private のリポジトリに README を置かない。
- ファイル名は kebab-case にする。
- 依存は完全一致のバージョンで固定し、`^` や `~` を使わない。
- リリース（本番デプロイ、TestFlight、ライブラリや tag のリリース）は手動の `workflow_dispatch` だけで行う。
- オープンソースのリポジトリでは、コードとコミットする設定ファイルに philtzjp 固有の値を入れない。

Vite+ は更新が速いため、設定キーや CLI オプションに迷ったら記憶に頼らず公式ドキュメントを引く。

- Vite+ ガイド https://viteplus.dev/guide/
- パッケージ管理 https://viteplus.dev/guide/package-management/

## 標準構成

TypeScript リポジトリの標準構成は次のとおりとする。

```text
package.json              # engines、devEngines、type: module、scripts を揃える
vite.config.ts            # defineConfig({ ... }) とリポジトリ固有の上書き
tsconfig.json             # extends "@startingpoint/config/tsconfig"
.fallowrc.jsonc           # extends "npm:@startingpoint/config/fallow" と固有設定
.gitignore                # philtzjp/startingpoint の .gitignore を写す
pnpm-workspace.yaml       # glob はリポジトリルールのカテゴリに従う。allowBuilds はリポジトリごと
AGENTS.md                 # START.md の案内とスキル導入手順
.vite-hooks/              # commit-msg や pre-commit の hook
.github/workflows/ci.yml  # philtzjp/startingpoint の ci.yml を写す。philtzjp/.github の Reusable Workflow を SHA で固定して呼ぶ
apps/<name>/              # デプロイ可能なアプリ。タスクは dev、build、test と CI 専用の deploy:production に揃える
packages/<name>/          # リポジトリ内の共有ライブラリ
```

- ワークスペース構成は `pnpm-workspace.yaml` で定義し、glob はリポジトリルールのカテゴリごとの形（`apps/*` と `packages/*` のほか、`plugins` など）に従う。`allowBuilds` はリポジトリごとに必要なものだけ宣言する。
- アプリと共有ライブラリの分離を維持する。デプロイ可能なアプリを `packages/` に置かず、共有ライブラリを `apps/` に置かない。ディレクトリ名は小文字にする（`apps/macos`）。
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

- `vite.config.ts` は `@startingpoint/config` の `defineConfig({ ... })` を土台にし、リポジトリ固有の設定だけを上書きする。`philtz()` は非推奨の別名。
- 整形の設定は `defineConfig()` の既定（2 スペース、セミコロンあり、ダブルクォート、幅 100）に固定する。`fmt` には `ignorePatterns` だけを書ける。ほかの項目を書くと `defineConfig()` が止まる。
- 相対の import には `./user.ts` のように読み込むファイルの拡張子を書く。共有 tsconfig は `moduleResolution: bundler`、`allowImportingTsExtensions`、`noEmit` で、Node は `.ts` を型を外してそのまま動かし、Vite と Nuxt 4 も `.ts` を解決する。`.js` に書き換えるのは tsc で出力するとき（pulumi）だけで、拡張子を省くと Node の ESM で読めない。`startingpoint/import-extension` が直す。
- 型だけの import は `import type { User } from "./user.ts"` の文に分け、`import { type User }` と混ぜない。`typescript/consistent-type-imports` と `import/consistent-type-specifier-style` が直す。
- 変数と定数は snake_case、関数は camelCase、型は PascalCase にする。既存のコードは書き換えず、新しく書く行のローカル変数から snake_case にする。`startingpoint/snake-case-locals` は、手元では origin の既定のブランチ、CI では `GITHUB_BASE_REF` のブランチと比べて、足した行と新しいファイルで、前からなかった名前だけを止める。Reusable CI は浅い clone で比べる先がないので見ず、commit の前の `vp staged` で効く。関数を入れる変数、export する変数、分割代入は見ない。
- `tsconfig.json` は `"@startingpoint/config/tsconfig"` を継承する。
- `.fallowrc.jsonc` は `"npm:@startingpoint/config/fallow"` を継承する。`fallow` の `extends` はオブジェクトをディープマージするが、配列は子設定で親を丸ごと置換する。固有の `ignoreDependencies`、`ignorePatterns`、`framework` を書くときは、親の要素が失われないように明示的に含める。

### `@startingpoint/runtime`

`./log`、`./error`、`./env`、および任意の `./sentry` サブパス export を 1 パッケージに統合している。本体（`./log`、`./error`、`./env`）は監視ベンダーの SDK に依存しない純粋な TypeScript パッケージであり、`@sentry/cloudflare` は `./sentry` 向けの optional `peerDependencies` とする。

- ログ、エラー、環境変数の処理は `@startingpoint/runtime` を使い、各リポジトリや呼び出し側で再実装しない。
- リポジトリ固有の責務である `db` や `prompt` などは `packages/<name>/` に切り出す。
- ログは OpenTelemetry の規約に合う JSON 1 行で出力し、`env` が秘密として宣言した値そのものを伏せる。
- エラーは `AppError` で `code`、`status`、`cause` の連鎖、`context` を保持し、`serializeError` とエラー文字列化で ORM 例外末尾の `\nparams:[\s\S]*$` を除去して Workers Logs と Sentry の双方から束縛値を省く。HTTP の応答は RFC 9457 に従い、`instance` に `request.id` を入れる。
- Workers とブラウザの監視基盤は Sentry を正本とする。Cloudflare の Workers tracing や OTLP `ObservabilityDestination` は二重課金とトレース分裂を防ぐため使わず、Workers Logs のみ有効のまま残す。`exceededCpu`、`exceededMemory`、`canceled` による isolate 強制終了の死角だけは Cloudflare の通知監視で補完する。
- Cloudflare Workers の監視配線は `@startingpoint/runtime/sentry`（`wrapWorker`、`wrapDurableObject`、`honoSentryErrorHandler`、`honoSentryMiddleware`、`defer`、`wrapQueueConsumer`、`wrapMcpServer`、`captureFailure`、`countMetric`、`withAiSpan`、`createHealthHandler`）を使い、各アプリ側の記述を 10 行から 20 行に抑える。自前の正規表現による `beforeSend` 系フックや `addLogSink` ブリッジ、envelope 解析モックテストは作らない。詳細な流量制御と取りこぼし防止規則は `sentry` スキルに従う。
- `SENTRY_DSN` は環境変数の任意項目とし、未設定または空文字のときは `withSentry` と `instrumentDurableObjectWithSentry` を一切通さない。`dataCollection` は `ExhaustiveDataCollection` で既定全閉鎖とし、リリース識別子は wrangler の `version_metadata`（`CF_VERSION_METADATA`）から自動取得させる。トレースは `/health` と tunnel を `0` で除外しつつ低い既定値（`0.05`）と `SENTRY_TRACES_SAMPLE_RATE` 上書きを持つ `tracesSampler` を使い、ログ連携は `@sentry/cloudflare` v11 の `consoleLoggingIntegration` で `warn` と `error` のみを Sentry Logs へ送る。
- 生の `ctx.waitUntil` は使わず `defer(ctx, operation, promise)` に統一する。`scheduled` は処理を `await` して `cronTriggersIntegration` で成否を記録し、Queue は `max_retries` 超過時に `fatal` を記録する。Hono の別インスタンスにも `app.onError(honoSentryErrorHandler())` を設定し、MCP は `wrapMcpServer` で例外と `isError: true` を捕捉する。メトリクスはスパンから導出できない業務上の件数や金額だけ送り、AI スパンは `gen_ai.chat` にモデル名・トークン数・費用だけ記録して入出力本文は送らない。
- ブラウザと Nuxt SSR では、Session Replay を既定で無効にし、`tunnel: true` と Worker 側 `serveTunnelIntegration({ allowedDsns: [...] })` で同一オリジン送信する（`allowedDsns` 必須）。Nuxt `cloudflare-module` SSR は `server/plugins` に `@sentry/nuxt/module/plugins` の `sentryCloudflareNitroPlugin` を名前付き import で配置し、`server/tsconfig.json` で `../.nuxt/tsconfig.server.json` を継承する。別オリジン API を呼ぶ場合は `tracePropagationTargets` と API 側 CORS `allowHeaders`（`sentry-trace`、`baggage`）を揃える。本番配布物からはソースマップアップロード直後に `.map` を削除し、Sentry API 障害で緊急デプロイが詰まらないようにする。
- Sentry のプロジェクト、サーバー側スクラバー、アラート、外形監視、Cron Monitor の設定は `philtzjp/pulumi` の `data/sentry.json` と `stacks/sentry` を唯一の正本とし、手作業で作らない。`@sentry/*` と `@opentelemetry/api` の版は `@startingpoint/config` の `spec.json` に合わせる。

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

- script 名はリポジトリルールの許可リストに従う。許可リスト外の名前は、`.github/repository.yml` に理由を添えて宣言しない限り警告になる。pnpm の組み込みコマンド名は禁止で、詳細は `deploy-safety` スキルに従う。
- 本番用の `deploy:production` はアプリ配下だけに置き、ルートには置かない。`GITHUB_ACTIONS=true` と対象のトークンがなければ即座に終了するガードを付ける。
- リリースのワークフローは `workflow_dispatch` だけで起動し、`push`、`schedule` などの自動トリガーを置かない。マージで自動では走らせない。
- pnpm の組み込みコマンドは `pnpm pm deploy` のように `pm` を付けて明示する。
- ルートに `verify` タスクを定義し、整形、lint、型検査、未使用コード検査、テストを一括実行できるようにする。
- `dev` のような常駐タスクや、ツールチェーン自身のインクリメンタルキャッシュを持つビルドタスクは `cache: false` にする。
- ビルド結果に影響する環境変数は明示し、環境の違いでキャッシュが誤って当たる状態を防ぐ。
- コミット前検査は `vite.config.ts` の `staged` と `.vite-hooks/` に統一する。

## Rust と Swift リポジトリの統一運用

TypeScript 以外が中心の Rust リポジトリと Swift リポジトリでも、`pnpm-workspace.yaml` や TypeScript 補助ツールを含む対象リポジトリでは操作面を `vp`、`.vite-hooks/`、`vite.config.ts` の `staged`、`vp run verify`、`.github` の言語別 Reusable CI に揃える。

### Rust リポジトリ

対象例は `plugins` と `notarium` である。

- `rust-toolchain.toml`、`rustfmt.toml`、`[workspace.lints]`、`cargo clippy`、`cargo test` を整備し、`vp run verify` に束ねる。
- Cargo 自身のインクリメンタルビルドと二重キャッシュになるため、Rust のビルドタスクは `cache: false` にする。
- 共有する crate は各リポジトリへコピーせず 1 か所にまとめ、Cargo 標準の git タグ依存で参照する。
- ログは `tracing` を使い、項目名を TypeScript と揃える。
- Rust ネイティブ製品の MELT 構成は実行形態ごとに次の 2 系統へ統一し、各アプリ側の初期化を 1 行に保つ。
  - ホスト寄生プラグイン型（`philtzjp/plugins` など DAW 動的ライブラリ）: ホストや他プラグインとの衝突を避けるためグローバルなネイティブクラッシュハンドラを有効にせず、`philtzjp/wrac` の `wrac-log` に統一する。FFI 境界の `catch_unwind`、リアルタイム音声スレッドから分離したロックフリーリングバッファ、`session.marker` による前回異常終了検知、`tracing` レイヤー統合、WebView 側の未捕捉 JS エラー転送を標準とする。
  - スタンドアロンアプリ型（`philtzjp/varflux` など単一プロセス + CEF）: `packages/log` に `sentry` クレートの `tracing` 連携（`LogLayer` は `WARN`・`ERROR` 限定、トレースは低サンプリング既定値 + 環境変数上書き）・panic フック・ガード `Drop` でのセッション終了フラッシュを閉じ込め、再試行断念と UI エラー通知の `ERROR` 昇格、子プロセス `stderr` の親プロセス伝播、CEF レンダラー側の JS エラー収集、配布ビルド時の fail-open な dSYM（macOS）および PDB（Windows）シンボルアップロードを整備する。詳細は `sentry` スキルに従う。

### Swift リポジトリ

対象例は `muonstream`、`skrivt`、`slotlight` である。

- テスト可能なロジックは Swift Package の `*Kit` へ分離する。
- Apple 公式の `swift format` と `swift test` を `vp run verify` に束ねる。
- `xcodebuild` を使うビルドタスクは `cache: false` にする。
- ディレクトリ名は `apps/macos` のように小文字にする。
- 重複する Xcode Cloud と TestFlight の workflow は `philtzjp/.github` の Reusable Workflow に統合する。

## 例外

次のリポジトリとフレームワークは標準構成の例外として扱う。

- `philtzjp/pulumi` は `stacks/` 構成と TypeScript 6 を維持する。`@pulumi/pulumi` が対応するまで TypeScript 7 一律化の対象外とする。
- Vue と Nuxt のアプリは `vp check` に加えて `nuxt typecheck` と `vue-tsc` を併用する。単体リポジトリも npm ではなく pnpm に移行し、`apps/web` の構成へ揃える。
- 既存の `node --test` は新規テストを `vp test` で書きつつ、別作業として段階的に移行する。

## 確定前に確認する

- `pnpm-lock.yaml` 以外のロックファイルである `package-lock.json` や `yarn.lock` が混ざっていないか。
- `turbo.json` や `lefthook.yaml` や `.githooks/` が残っていないか。
- デプロイ可能なアプリが `packages/` に、共有ライブラリが `apps/` に入っていないか。
- パッケージ名が `@<repo>/<pkg>` になっているか。古い `@<org>/` が残っていないか。
- 内部パッケージが `"private": true` と `exports` を持ち、リポジトリ内依存が `workspace:*` になっているか。
- リリースのワークフローが `workflow_dispatch` だけで起動しているか。
- 組み込みコマンド名の script がなく、`deploy:production` がアプリ配下だけにあり、ガードが付いているか。
- 共有設定が `@startingpoint/config` を継承し、`.fallowrc.jsonc` の配列設定で親の要素が欠けていないか。
- ログ、エラー、環境変数に `@startingpoint/runtime` を使い、呼び出し側で再実装していないか。
- `.vite-hooks/` と `vite.config.ts` の `staged` に統一されているか。
- `AGENTS.md` 単独運用になっており、`CLAUDE.md` がないか。private のリポジトリに README がないか。
- ファイル名が kebab-case か、依存が完全固定か。共有の依存が `@startingpoint/config` の spec の版か。
- `fmt` に `ignorePatterns` のほかを書いていないか。相対の import に拡張子があり、型だけの import が `import type` の文か。新しく書いたローカル変数が snake_case か。
- 構成の検査がリポジトリルールで通っているか。
- Rust のビルドタスクと Swift の `xcodebuild` タスクが `cache: false` になっているか。
- `pulumi` の `stacks/` と TypeScript 6、Vue と Nuxt の `nuxt typecheck` 併用といった例外を壊していないか。
- オープンソースのリポジトリに philtzjp 固有の値を書き込んでいないか。
- `vp run verify` が通るか。
