# Cloudflare Workers 版

注文画面・API・PDF 生成・定期送信を提供する本体 Worker です。D1 は
`bulkpurchase-db`、本番 URL は `https://bulkpurchase-worker.myouougoma.workers.dev/` です。
旧入口 `bulkpurchase.showway.biz` は Redirect Rule で本番 URL へ飛ばしており、`edge-proxy/` の中継は使っていません。

## 開発と確認

```bash
cd worker
npm ci
cp .dev.vars.example .dev.vars
npm run d1:migrate:local
npm run dev
npm run check
npx wrangler deploy --dry-run
npx wrangler deploy --dry-run --config ../edge-proxy/wrangler.jsonc
```

`.dev.vars` はローカル用で、Git に含めません。

## 本番設定とデプロイ

`wrangler.jsonc` に本体 Worker と D1 の接続先があります。本体 Worker と D1 は
`account_id` が `11491cf8…` のアカウント (`myouougoma.workers.dev`) にあります。
デプロイ前に、使う API トークンがこのアカウントのものか確認してください。
`showway.biz` のアカウントのトークンでは本体 Worker をデプロイできません。

本体 Worker には `AUTHENTIK_CLIENT_SECRET` と `SESSION_SECRET` が必要です。
通知メールを使う場合は `RESEND_API_KEY` と `RESEND_FROM` も設定します。
秘密値は Wrangler Secret に保管します。

```bash
cd worker
npm run d1:migrate:remote
npm run deploy
```

`edge-proxy` は使っていないので、通常のデプロイでは再デプロイしません。CI は今も
dry-run でビルドだけ確認しています。扱いは [edge-proxy/README.md](../edge-proxy/README.md) を参照してください。

Authentik の登録済み戻り先は
`https://bulkpurchase-worker.myouougoma.workers.dev/auth/callback` です。
旧入口用の `https://bulkpurchase.showway.biz/session/authentik/callback` も残っています。
死活確認は `https://bulkpurchase-worker.myouougoma.workers.dev/health` です。

## データ保全

本番 D1 のエクスポート例。ファイルには注文と個人情報が含まれるため、Git 管理外の
安全な場所に置いてください。

```bash
cd worker
mkdir -p ../backups
npx wrangler d1 export bulkpurchase-db --remote --output ../backups/bulkpurchase-db.sql
```

Rails 版は廃止作業中です。旧ソースと移行用スクリプトは Git コミット `9e39fe9` にあります。
廃止の進捗と本番での確認項目は `docs/rails-retirement.md` を参照してください。
