# 独自ドメイン中継Worker

> 2026-12-08 から使っていない。`bulkpurchase.showway.biz` は `showway.biz` ゾーンの Redirect Rule で
> `https://bulkpurchase-worker.myouougoma.workers.dev` へ 302 で飛ばしている (Redirect Rule は Worker より先に処理される)。
> 以下は中継していたころの説明。

`bulkpurchase.showway.biz` を、本体Worker
`https://bulkpurchase-worker.myouougoma.workers.dev` へ中継します。

このWorkerは `showway.biz` のCloudflareアカウントにあり、本体WorkerとD1は別の
Cloudflareアカウントにあります。Authentikの戻り先URLを維持するため、`X-Bulkpurchase-Host`
ヘッダーで本体Workerへ独自ドメイン名を伝えます。

デプロイ:

```bash
npx --prefix worker wrangler deploy --config edge-proxy/wrangler.jsonc
```
