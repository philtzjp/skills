---
name: deploy
description: 本番デプロイと本番データ操作の運用判断基準。CI の workflow_dispatch 限定、組み込みコマンド名 script の禁止、deploy:production と startingpoint-require-ci、wrangler の account_id 禁止、templates/deploy.yml の正本は philtzjp/startingpoint に置き、このスキルでは重複させない。ロールバック不可能な本番操作の確認境界、@startingpoint/config を入れないリポジトリでの同等ガード、wrangler secret put や --remote の誤操作防止を扱う。デプロイ、リリース、wrangler、--remote、secret put、本番 DB や本番リソースの操作を行うときに使う。
---

# deploy

本番デプロイの標準方針、pnpm 組み込みコマンド名 script の禁止、`deploy:production` と `startingpoint-require-ci`、リモート DB マイグレーションの CI 限定、`pnpm pm deploy`、wrangler 設定への `account_id` 直書き禁止、ワークフロー雛形（`templates/deploy.yml`）、および静的検査（`startingpoint-check-repository`）の正本は `philtzjp/startingpoint`（`START.md` と `@startingpoint/config`）にある。このスキルではそれらを複製せず、運用上の判断境界と `@startingpoint/config` を使わないリポジトリでの適用だけを定める。

## 確認の境界

確認はロールバック不可能な作業に限る。エージェントがすでに実行できる操作（`pulumi up` や `gh workflow run` による `workflow_dispatch` のデプロイなど）に許可を求めても、実行できる事実も起きる結果も変わらない。安全は確認の手間ではなく、`philtzjp/startingpoint` が定める CI 限定と実行ガードに置く。

確認が必要なロールバック不可能な操作の例は次のとおりとする。

- 本番データベースのテーブルやカラムの削除、バックアップなしの不可逆なデータ書き換え
- 切り替え猶予のない本番シークレットや鍵の失効、ローテーション
- DNS やドメインの移管、外部サービスの課金プラン変更やアカウント削除

確認なしで自律的に進めてよい操作の例は次のとおりとする。

- `workflow_dispatch` による本番デプロイやリリースの起動
- PR の作成、テスト、検証、マージラベルの付与

## `@startingpoint/config` を使わないリポジトリ

Rust や Swift、単体スクリプトなど `@startingpoint/config` を導入していないリポジトリでも、`philtzjp/startingpoint` のデプロイ方針と同等の技術的なガードを置く。

- リリースとデプロイのワークフローは `workflow_dispatch` のみとし、自動トリガーを置かない。
- 本番へ反映するスクリプトの先頭で `GITHUB_ACTIONS=true` と対象シークレットの存在を確認し、満たさなければ即座に終了させる。
- CI のワークフローは GitHub Environment を指定し、必要なシークレットだけを `env` に渡す。
- ローカル環境から `wrangler deploy`、`wrangler secret put`、`wrangler d1 migrations apply --remote` を直接実行しない。ローカル検証では `--local` のみを使う。

## 確定前に確認する

- ロールバック不可能な本番データやリソースの操作が含まれていないか。含まれる場合だけ事前に確認したか。
- `@startingpoint/config` を使わないリポジトリで、`GITHUB_ACTIONS=true` と認証情報の実行ガードおよび `workflow_dispatch` 限定が抜けていないか。
- ローカル向けの手順やコマンドに `--remote`、`wrangler deploy`、`wrangler secret put` が混ざっていないか。
- 「エージェントはデプロイしない」「ユーザーが明示的に依頼したときだけ」のような、自律を妨げる記述が残っていないか。
