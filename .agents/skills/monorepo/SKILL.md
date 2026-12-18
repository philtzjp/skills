---
name: monorepo
description: Vite+ と pnpm ワークスペースのパッケージ設計、タスクキャッシュ、Rust と Swift リポジトリでの統一運用、および標準構成の例外（pulumi、Vue・Nuxt、node --test 移行）を定義する。リポジトリの基本構成、リポジトリルール、@startingpoint/config、@startingpoint/runtime、デプロイ方針の正本は philtzjp/startingpoint に置き、このスキルでは重複させない。新規パッケージ追加、package.json の生成と依存管理、vite.config.ts のタスクキャッシュ設定、Rust や Swift リポジトリの構成変更、例外対象リポジトリの作業時に使う。
---

# monorepo

リポジトリの基本構成、リポジトリルール（`.github/repository.yml`、script 名、依存バージョン固定、ファイル名、`AGENTS.md` と README、整形、import 拡張子、変数命名）、`@startingpoint/config`、`@startingpoint/runtime`、およびデプロイ方針の正本は `philtzjp/startingpoint`（`START.md` と共有パッケージ）にある。このスキルではそれらを複製せず、ワークスペース運用上の補足と例外だけを定める。

## 方針

- 各リポジトリは単一のモノレポへ統合せず、独立したまま同じ構成とツールへ揃える。
- パッケージマネージャーは pnpm に統一し、ロックファイルは `pnpm-lock.yaml` だけをコミットする。
- 整形、lint、型検査は `vp check` を使い、`tsc --noEmit` は使わない。
- 未使用コード、未使用依存、重複、複雑さ、セキュリティの検査は `fallow` を使い、Knip は使わない。`.fallowrc.jsonc` の `extends` は配列を丸ごと置換するため、固有の `ignoreDependencies`、`ignorePatterns`、`framework` を書くときは親の要素が失われないよう明示的に含める。
- 単体テストは `vp test`（Vitest）を標準とする。仕様に照らしたテストはロジックが重いパッケージに限り TanStack Oracles を試してよいが、標準にはしない。
- Cloudflare Workers のローカル開発は `wrangler dev` ではなく `@cloudflare/vite-plugin` と `vp dev` を使う。
- オープンソースのリポジトリでは、コードとコミットする設定ファイルに philtzjp 固有の値を入れない。

Vite+ は更新が速いため、設定キーや CLI オプションに迷ったら記憶に頼らず公式ドキュメントを引く。

- Vite+ ガイド https://viteplus.dev/guide/
- パッケージ管理 https://viteplus.dev/guide/package-management/

## ワークスペースとパッケージ設計

- アプリと共有ライブラリの分離を維持する。デプロイ可能なアプリを `packages/` に置かず、共有ライブラリを `apps/` に置かない。ディレクトリ名は `apps/macos` のように小文字にする。
- ネストしたパッケージを作らない。
- `pnpm-workspace.yaml` の `allowBuilds` はリポジトリごとに必要なものだけ宣言する。
- リポジトリ内の内部パッケージには `"private": true` を設定する。
- 各 `package.json` に `exports` を定義し、`main` より `exports` を優先する。
- 同じリポジトリ内のパッケージ間依存は `workspace:*` プロトコルで参照する。
- 別リポジトリから `.tgz` や git 参照で取得される共有パッケージには `workspace:*` 依存を残さない。pnpm が別リポジトリからのインストール時に `workspace:*` を解決できないためである。
- ログ、エラー、環境変数は `@startingpoint/runtime` を使い、リポジトリ固有の責務である `db` や `prompt` などを `packages/<name>/` に切り出す。監視配線の詳細は `sentry` スキルに従う。

## package.json の生成と依存管理

`package.json` をゼロから手書きしない。ルート、`apps/*`、`packages/*` のいずれでもコマンドで生成する。

```sh
pnpm init                     # package.json を生成する
pnpm create <template>        # フレームワークの scaffolder を使う
```

依存関係の追加、更新、削除はコマンドで行う。

```sh
vp add --filter @<repo>/api zod                               # 特定パッケージの外部依存
vp add --filter @<repo>/api --workspace @<repo>/core          # 内部依存を workspace:* で解決
vp update --filter @<repo>/api
vp remove --filter @<repo>/api zod
```

- ルート以外を対象にするときは `--filter` でパッケージを指定する。
- ワークスペース内部依存には `--workspace` を併用する。
- `dependencies`、`devDependencies`、`peerDependencies` を原則として直接編集しない。URL 固定の `.tgz` をバージョン更新したときは、必ず `vp install` を実行して `pnpm-lock.yaml` を同期する。
- コマンドで設定できないフィールドである `name`、`private`、`type`、`engines`、`devEngines`、`exports`、`scripts` だけ、生成済みの `package.json` に最小限の編集を加える。

## タスク定義とキャッシュ

タスクの依存関係とキャッシュ設定は `vite.config.ts` に書く。`turbo.json` は作らない。

- `dev` のような常駐タスクや、ツールチェーン自身のインクリメンタルキャッシュを持つビルドタスクは `cache: false` にする。
- ビルド結果に影響する環境変数は明示し、環境の違いでキャッシュが誤って当たる状態を防ぐ。

## Rust と Swift リポジトリの統一運用

TypeScript 以外が中心の Rust リポジトリと Swift リポジトリでも、`pnpm-workspace.yaml` や TypeScript 補助ツールを含む対象リポジトリでは操作面を `vp`、`.vite-hooks/`、`vite.config.ts` の `staged`、`vp run verify`、`.github` の言語別 Reusable CI に揃える。

### Rust リポジトリ

対象例は `plugins` と `notarium` である。

- `rust-toolchain.toml`、`rustfmt.toml`、`[workspace.lints]`、`cargo clippy`、`cargo test` を整備し、`vp run verify` に束ねる。
- Cargo 自身のインクリメンタルビルドと二重キャッシュになるため、Rust のビルドタスクは `cache: false` にする。
- 共有する crate は各リポジトリへコピーせず 1 か所にまとめ、Cargo 標準の git タグ依存で参照する。
- ログは `tracing` を使い、項目名を TypeScript と揃える。
- Rust ネイティブ製品の MELT 構成は実行形態ごとにホスト寄生プラグイン型（`philtzjp/wrac` の `wrac-log`）とスタンドアロンアプリ型（`packages/log` に `sentry` クレートを集約）へ統一する。詳細は `sentry` スキルに従う。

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
- デプロイ可能なアプリが `packages/` に、共有ライブラリが `apps/` に入っていないか。
- 内部パッケージが `"private": true` と `exports` を持ち、リポジトリ内依存が `workspace:*` になっているか。外部から `.tgz` や git 参照で取得されるパッケージに `workspace:*` が残っていないか。
- `.fallowrc.jsonc` の配列設定で親の要素が欠けていないか。
- Rust のビルドタスクと Swift の `xcodebuild` タスクが `cache: false` になっているか。
- `pulumi` の `stacks/` と TypeScript 6、Vue と Nuxt の `nuxt typecheck` 併用といった例外を壊していないか。
- オープンソースのリポジトリに philtzjp 固有の値を書き込んでいないか。
- `vp run verify` が通るか。
