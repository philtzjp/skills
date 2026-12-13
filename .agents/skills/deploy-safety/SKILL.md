---
name: deploy-safety
description: 本番デプロイと本番データ操作の安全方針。デプロイは CI（GitHub Actions と GitHub Environment のシークレット）だけで行い、ローカルでは行わない。pnpm 11 以降が package.json の deploy・clean・setup・rebuild・tasks などの script を組み込みコマンドより優先する問題、script 名の禁止規則、アプリ配下の `ship` と実行ガード、`pnpm pm deploy`、リモート DB マイグレーションの CI 限定、wrangler 設定への account_id 直書き禁止、AGENTS.md への記載。デプロイ、リリース、wrangler、`--remote`、`secret put`、本番 DB 操作、package.json の scripts 追加、CI ワークフローの作成や変更を行うときに使う。
---

# deploy-safety

## 背景

pnpm 11.0 以上（12.6 以降も同様。組織は 12.29.0）は、`package.json` に `deploy`・`clean`・`setup`・`rebuild`・`tasks` という名前の script があると、組み込みコマンドの代わりにその script を実行する。組み込みのコピーを意図した `pnpm --filter X deploy <dir>` が、開発者のローカル認証情報で本番デプロイを起動しうる。philtzjp/phon で実際に起きかけた。

## 規則

1. MUST: 本番デプロイは CI（GitHub Actions）だけで行う。認証情報は GitHub Environment のシークレットから渡す。
2. NEVER: エージェントはローカルでデプロイしない。`wrangler deploy`、`wrangler secret put`、本番向け `vp run` などを実行せず、ローカルの認証情報を使わない。
3. NEVER: pnpm の組み込みコマンド名（`deploy`、`clean`、`setup`、`rebuild`、`tasks`、`publish`、`pack`、`install`）の script を作らない。
4. MUST: アプリ配下の本番用 script は `ship` と名付け、ガードを付ける。
5. NEVER: ワークスペースのルートに本番用 script を置かない。
6. MUST: リモート DB マイグレーション（`wrangler d1 migrations apply --remote` など）は CI だけで実行する。ローカルでは `--local` だけを使う。
7. NEVER: wrangler の設定に `account_id` を直書きしない。CI が `CLOUDFLARE_ACCOUNT_ID` を渡す。
8. MUST: 組み込みコマンドを呼ぶときは `pnpm pm <command>` と明示する。たとえば組み込みのコピーは `pnpm --filter X pm deploy <dir>`。
9. MUST: デプロイのワークフローは `workflow_dispatch` だけで起動する。`push`、`pull_request`、`schedule`、`workflow_run` などの自動・定期のトリガーを置かず、main への push でデプロイしない。
10. MUST: デプロイは常にコードの変更やマージとは別の、手動の工程にする。エージェントが `gh workflow run` で dispatch してよいのは、ユーザーが明示的に依頼した、その単独の工程としてのときだけとする。コードの変更、PR、マージと同じ作業に含めない。
11. MUST: 各リポジトリの `AGENTS.md` に、エージェントはローカルでデプロイしないこと、デプロイは CI の `workflow_dispatch` だけで行うこと、dispatch は単独の明示的な工程としてだけ行うことを書く。

## ガード

`ship` は、CI 以外と認証情報なしでは即座に終了させる。

```json
{
  "scripts": {
    "ship": "node scripts/ship.mjs"
  }
}
```

```js
// apps/<name>/scripts/ship.mjs
import { spawnSync } from 'node:child_process'

if (process.env.GITHUB_ACTIONS !== 'true' || !process.env.CLOUDFLARE_API_TOKEN) {
  console.error('ship は CI（GITHUB_ACTIONS=true と CLOUDFLARE_API_TOKEN）でのみ実行できる')
  process.exit(1)
}

const result = spawnSync('wrangler', ['deploy'], { stdio: 'inherit' })
process.exit(result.status ?? 1)
```

```yaml
# .github/workflows/deploy.yml
on:
  workflow_dispatch:
```

- 対象に応じて `CLOUDFLARE_API_TOKEN` を該当のトークンに置き換える。
- CI のワークフローは GitHub Environment を指定し、そのシークレットだけを `env` に渡す。

## 確定前に確認する

- `package.json` に組み込みコマンド名の script が残っていないか。
- ルートの `package.json` に本番用 script がないか。
- `ship` にガードがあるか。
- デプロイのワークフローが `workflow_dispatch` だけで起動し、`push` や `schedule` などのトリガーがないか。
- `--remote` や `wrangler deploy` がローカル向けの手順や script に残っていないか。
- `wrangler.jsonc` に `account_id` が入っていないか。
- `AGENTS.md` にデプロイ禁止の記載があるか。
