---
source-git-commit: cd6e1b8e3b3c77933ec79da49fb81f459ad528f1
workflow-type: tm+mt
source-wordcount: '159'
ht-degree: 100%
---
# スニペット

## Adobe Brand Visibility でのルーティングステータスの確認 {#verify-routing-status-in-ui}

トラフィックルーティングのステータスは、Adobe Brand Visibility UI でも確認できます。 **顧客設定**&#x200B;に移動し、「**CDN 設定**」タブを選択します。

![AI エージェントへ最適化をデプロイ - 完了](/help/assets/optimize-at-edge/byocdn-CDN-traffic-routed-tick.png)

## ファイアウォールルールによる Edge での最適化の許可（オプション） {#waf-allowlist-setup}

CDN で WAF または Bot Manager を使用している場合：

* Optimize at Edge サービスがオリジンコンテンツを取得できるよう、WAF または Bot Manager で `*AdobeEdgeOptimize/1.0*` ユーザーエージェントを許可リストに追加します。
* ファイアウォールでユーザーエージェント以外の追加の検証が必要な場合は、シークレット（例：`openssl rand -hex 32`）を生成し、次の操作を行ってください。
  * 他の `x-edgeoptimize-*` ヘッダーとともに、ルーティングルールにシークレットを含む `x-edgeoptimize-fetcher-key` を追加します。
  * `x-edgeoptimize-fetcher-key` が同じシークレットと一致するリクエストを許可するよう、WAF または Bot Manager のルールを追加します。
* Edge での最適化は、このヘッダーをそのまま転送するため、お客様が鍵のライフサイクル全体を管理することになります。

## 概要に戻る {#return-to-overview}

利用可能な機会、自動最適化ワークフロー、FAQ など、Optimize at Edge について詳しくは、[Optimize at Edge の概要](/help/dashboards/optimize-at-edge/overview.md)に戻ってご確認ください。
