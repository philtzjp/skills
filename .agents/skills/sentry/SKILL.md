---
name: sentry
description: Sentry を正本とする薄い MELT 監視の設計・実装・監査。Cloudflare Workers・ブラウザ・Nuxt SSR（@startingpoint/runtime/sentry）と Rust ネイティブ製品（ホスト寄生プラグインの wrac-log、スタンドアロンと子プロセス CEF の packages/log）の双方を対象とし、fail-open、DSN 未設定時の素通し、PII と ORM params: の秘匿、低サンプリング既定値と環境変数上書き、構造化ログの WARN/ERROR 限定、例外や panic にならない致命的業務エラーと再試行断念の ERROR 昇格、ガード Drop による終了時フラッシュ、子プロセス stderr の親プロセスへの伝播、dSYM・PDB・ソースマップ配布を定める。Sentry SDK の導入、監視配線、エラー通知、ロギング、トレース、デプロイ時のシンボルやソースマップ送信を実装・変更・レビューするときに使う。
---

# sentry

## 原則

全リポジトリの MELT 監視は Sentry を正本とし、各アプリ側の監視配線を初期化 1 行または 10 行から 20 行の薄い呼び出しに閉じ込める。監視コード自体の肥大化、自前の正規表現フックの乱立、監視障害による業務処理の停止、例外にならない業務エラーの取りこぼし、高頻度トレースと `INFO` ログによる枠枯渇を技術的な規則で防ぐ。

## 共通の不変条件

1. MUST: 監視基盤は Sentry を正本とする。Cloudflare の Workers tracing や OTLP `ObservabilityDestination` は二重課金とトレース分裂を招くため無効とし、Cloudflare Workers Logs のみ有効のまま残す。`exceededCpu`、`exceededMemory`、`canceled` による Worker isolate 強制終了の死角だけを Cloudflare 側の通知監視で補完する。
2. MUST: すべての監視配線、オプション構築、エラー捕捉、メトリクス送信、スパン生成、フラッシュ、シンボル送信を fail-open にする。監視コードの不具合や Sentry API の障害で本体の業務処理やビルド・リリースを決して落とさない。
3. MUST: `SENTRY_DSN` や `<APP>_SENTRY_DSN` は環境変数の任意項目とし、未設定または空文字のときは SDK のラッパーやクライアント初期化を一切通さない素の実行経路にする。テストと通常の手元開発では Sentry を通さず、手元で実送信を検証するときだけ環境変数で明示的に DSN を渡す。ローカルでビルドした DSN 未埋め込みバイナリは既定で no-op になることを前提とする。
4. MUST: 利用者情報、ヘッダー、Cookie、クエリ、HTTP 本文、AI と MCP の入出力本文、DB 束縛値を既定で全閉鎖にする。ORM 例外末尾の `\nparams:` 以降と認証情報キーである `license`、`token`、`secret`、`password`、`authorization`、`api_key`、`apikey`、`cookie` は、標準出力やログファイルと Sentry 送信の双方から除去する。
5. NEVER: 本番のトレースサンプリング率を `1.0` 固定にしない。エラーと `fatal` イベントは 100% 送信を維持しつつ、トレースの既定値は `0.05` 程度の低サンプリングとし、調査時だけ `SENTRY_TRACES_SAMPLE_RATE` または `<APP>_SENTRY_TRACES_SAMPLE_RATE` 環境変数でデプロイや再ビルドなしに引き上げられるようにする。`/health` の外形監視とブラウザ中継の tunnel 経路はサンプリング率 `0` で除外する。
6. NEVER: `INFO` や `DEBUG` のログを常時 Sentry Logs へ送信しない。Sentry Logs に流す構造化ログは `WARN` と `ERROR` のみに限定し、`INFO` ログはエラー発生時だけ直近の履歴がイベントに添付される標準の Breadcrumb とローカルログまたは Workers Logs に委ねて月間ログ枠の枯渇を防ぐ。
7. MUST: Application Metrics には所要時間や HTTP ステータスのようなスパン属性から導出できる値を送らず、業務上の件数や金額、またはフレーム処理時間分布のように低サンプリングのスパンからは得られない指標だけを送る。

## 取りこぼしを防ぐエラー昇格規則

SDK とロガーを初期化しただけでは、フレームワークや状態機械が内部で捕捉して応答や UI 通知へ変換した失敗は 1 件も Sentry Issue にならない。例外や panic として外に出ない失敗を次の規則で必ず捕捉する。

### Web と Cloudflare Workers

1. MUST: Worker エントリは `@startingpoint/runtime/sentry` の `wrapWorker` で包み、Durable Object は `wrapDurableObject` で包んで `alarm()` の例外と `rpcTracePropagationBindings` を有効にする。
2. MUST: Hono インスタンスごとに `app.onError(honoSentryErrorHandler())` を設定する。`app.route` で束ねていない MCP 用などの別 Hono インスタンスにも漏れなく設定する。
3. MUST: 例外を内部で HTTP 応答へ変えるライブラリである Better Auth の `onAPIError` 等や、例外を投げずに返した 5xx 応答を、`honoSentryMiddleware`、`honoSentryResponseMiddleware`、`createLibraryErrorReporter`、`captureFailure` で `operation` タグ付きで記録する。
4. NEVER: 生の `ctx.waitUntil` を直接呼ばない。すべて `defer(ctx, operation, promise)` を通し、reject 時の `captureFailure` と `flush` を行う。
5. MUST: `scheduled` ハンドラは処理を `waitUntil` に逃がさず `await` して返し、`cronTriggersIntegration` に正確な成否を記録させる。
6. MUST: Queue consumer は `wrapQueueConsumer` に wrangler 設定と一致する `maxRetries` を渡し、`message.attempts > maxRetries` の最終試行失敗を `fatal` レベルで記録する。
7. MUST: MCP サーバーは `wrapMcpServer` で包み、例外だけでなく `isError: true` を返したツール失敗も記録する。

### Rust ネイティブ製品とマルチプロセス構成

Rust の `sentry::integrations::tracing::ErrorLayer` は `tracing::Level::ERROR` のイベントだけを Sentry Issue に変換し、`WARN` は Logs と Breadcrumb にしか送らない。そのため GUI アプリや常駐プロセスで `Result::Err` を `tracing::warn!` だけで処理すると、機能が完全に停止していても Sentry Issue が 0 件になる。

1. MUST: 再試行途中の失敗と、機能停止が確定した失敗のログレベルを明確に分ける。
   - 一時的な失敗で自動再試行が残っている段階では `tracing::warn!` を使い、ノイズと重複 Issue を防ぐ。
   - 再試行ポリシーが上限に達して起動や復旧を断念した時点、またはユーザーに `ERR` トーストやエラー通知を表示して操作が失敗した時点では、必ず構造化フィールド付きで `tracing::error!` を発火させる。
   - 毎フレーム走るレンダーループやポーリング内で同じエラーが繰り返される場合は、通知ストア等で重複排除した初回遷移時だけに `tracing::error!` を出し、同一セッションでのイベント洪水を防ぐ。
2. MUST: `ClientInitGuard` を保持するテレメトリガード構造体には必ず `impl Drop` を実装し、`Drop` 内で `sentry::end_session()` とタイムアウト付き `client.flush(...)` を fail-open で実行する。
   - 短命な CLI やヘルパープロセスが早期リターンやエラー終了するときでも、呼び出し側の手動 `flushTelemetry()` 呼び忘れでイベントが欠落しないようにする。
   - macOS の `winit` イベントループのように OS 終了時に `main` のスタック巻き戻しを通らない場合がある GUI アプリでは、`App::exiting` 等の終了フックでも同じ冪等な `flushTelemetry()` を呼び、`std::process::exit` を呼ぶ経路ではその直前に必ず呼ぶ。
3. NEVER: 親プロセスから起動する子プロセスやヘルパープロセスで、`stdout` を IPC プロトコルに使いながら `stderr` を `Stdio::inherit()` のまま放置しない。
   - `stderr` を `Stdio::inherit()` にすると、子プロセスが初期化失敗で終了した際に親プロセスからは `"stdout closed"` としか見えず、親のログファイル、画面のエラー通知、親側 Sentry Issue のすべてで根本原因が失われる。
   - 子プロセスの `stderr` は `Stdio::piped()` で読み取って親プロセスの `tracing` に転送し、子プロセス異常終了時には直近の `stderr` エラー行を終了理由に合流させて親の `tracing::error!` と UI エラー通知の両方に実際の原因を残す。パイプ読み取りスレッドはプロセス停止期限内に確実に join する。
4. MUST: 前回セッションのクラッシュや強制終了を検知する `session.marker` を持つアプリでは、次回起動時にマーカーが残っていた場合に `reportAbnormalPreviousSession` で `Warning` 以上のタグ付きイベントを Sentry に報告する。

## 環境別の標準構成

### Cloudflare Workers

`@startingpoint/runtime/sentry` を使い、wrangler 設定には `version_metadata` バインディング `CF_VERSION_METADATA` を必ず宣言する。`observability.traces.enabled` は設定しない。

```ts
import { Hono } from "hono";
import {
  createHealthHandler,
  defer,
  honoSentryErrorHandler,
  honoSentryMiddleware,
  wrapWorker,
} from "@startingpoint/runtime/sentry";

const app = new Hono();
app.use("*", honoSentryMiddleware());
app.onError(honoSentryErrorHandler());
app.get("/health", createHealthHandler());

export default wrapWorker({
  fetch(request, env, ctx) {
    defer(ctx, "audit.log", Promise.resolve());
    return app.fetch(request, env, ctx);
  },
});
```

### ブラウザと Nuxt SSR

1. MUST: Session Replay は既定で無効にする。
2. MUST: ブラウザからの送信は `tunnel: true` と同一オリジン Worker 側の `serveTunnelIntegration({ allowedDsns: [...] })` を使う。踏み台悪用を防ぐため自組織 DSN を列挙した `allowedDsns` の指定を必須とする。
3. MUST: Nuxt を `cloudflare-module` で SSR する場合は `server/plugins` に `@sentry/nuxt/module/plugins` から `sentryCloudflareNitroPlugin` を名前付き import で配置し、`server/tsconfig.json` で `../.nuxt/tsconfig.server.json` を継承する。
4. MUST: ブラウザから別オリジンの API Worker を呼ぶ場合は `tracePropagationTargets` を設定し、API 側の CORS `allowHeaders` に `sentry-trace` と `baggage` を含める。
5. MUST: `deploy:production` でソースマップをアップロードした直後に配布ディレクトリから `.map` を削除して公開を防ぐ。

### Rust ネイティブ製品

実行形態ごとに次の 2 系統へ統一し、アプリ側の初期化は 1 呼び出しに保つ。

1. **ホスト寄生プラグイン型**: DAW プロセス内に動的ライブラリとして読み込まれる `philtzjp/plugins` 等では、ホストや他プラグインとのシグナル・例外ハンドラ衝突を避けるためグローバルなネイティブクラッシュハンドラを有効にせず、`philtzjp/wrac` の `wrac-log` に統一する。FFI 境界の `catch_unwind`、リアルタイム音声スレッドから分離したロックフリーリングバッファ、`session.marker` による前回異常終了検知、`tracing` レイヤー統合、WebView 側の未捕捉 JS エラー転送を行う。
2. **スタンドアロンおよび子プロセス CEF 型**: `philtzjp/varflux` 等では `packages/log` に `sentry` クレートの初期化、フィルタ付き `SpanLayer`・`LogLayer`・`BreadcrumbLayer`・`ErrorLayer`、panic フック、`SentryTelemetryGuard` の `Drop` フラッシュ、PII と `params:` のスクラバーを集約する。CEF レンダラーの全ページで `window.addEventListener("error", ...)` と `window.addEventListener("unhandledrejection", ...)` を捕捉して `console.error` 経由で Rust 側の `tracing::error!` に渡し、配布ビルド時には macOS の dSYM と Windows の PDB を `SENTRY_AUTH_TOKEN` 未設定時や API 障害時にリリースを止めない fail-open 手順でアップロードする。

```rust
pub const DEFAULT_TRACES_SAMPLE_RATE: f32 = 0.05;

impl Drop for SentryTelemetryGuard {
    fn drop(&mut self) {
        if self.enabled {
            flushTelemetry();
        }
    }
}
```

## インフラと検査の正本

- Sentry のプロジェクト、組織レベルの `dataScrubber`・`dataScrubberDefaults`・`scrubIPAddresses`・`storeCrashReports`、新規 Issue と再発と `fatal` のアラート、`/health` 外形監視、Cron Monitor の設定は `philtzjp/pulumi` の `data/sentry.json` と `stacks/sentry` を唯一の正本とし、ダッシュボード上で手作業作成しない。
- `@sentry/*` と `@opentelemetry/api` のバージョン固定および設定検査は `@startingpoint/config` の `spec.json` と `startingpoint-check-repository` の `sentry-config` ルールで行い、`vp run verify` で常時検証する。
- 単体テストでは Sentry SDK の内部 envelope バイナリ形式を解析する自前モックハーネスを作らない。秘匿処理、DSN 未設定時の素通し、fail-open、サンプリング除外、非例外エラーの `ERROR` 昇格と `Drop` フラッシュの検証に限定する。

## 確定前に確認する

- `SENTRY_DSN` 未設定時に SDK ラッパーを通さず素通しになり、既存テストとローカル開発がそのまま動くか。
- 監視内部の例外や `SENTRY_AUTH_TOKEN` 未設定や Sentry API 障害に対して fail-open になっているか。
- トレース既定値が `1.0` 固定になっておらず、`/health` と tunnel が `0` で除外され、環境変数で動的にサンプリング率を引き上げられるか。
- Sentry Logs への常時送信が `WARN` と `ERROR` のみに絞られ、`INFO` が Breadcrumb 側に留まっているか。
- Hono の複数インスタンス、非例外の 5xx、`defer` 以外の生 `waitUntil`、Queue 最終試行、MCP の `isError: true`、Rust の UI エラー通知と再試行上限断念のいずれも取りこぼさず `ERROR` または `captureFailure` に届くか。
- Rust のテレメトリガードに `impl Drop` のフラッシュがあり、子プロセスの `stderr` が親プロセスのログと終了理由に伝播しているか。
- ORM の `params:` と秘密キーがログと Sentry の両方から除去され、本番配布物に `.map` が残らないか。
- `vp run verify` で `sentry-config` と `dependency-versions` の検査が通るか。
