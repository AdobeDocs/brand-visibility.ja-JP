---
title: Edge での最適化 - Akamai（BYOCDN）
description: Adobe Brand VisibilityのEdgeでAkamai BYOCDN for Optimizeを設定する方法について説明します。
feature: Opportunities
autotag-review: '2026-07-15T17:40:02.356Z'
TQID: 'https://experienceleague.adobe.com/XlHpXbtxqPl-XQQKWeQc3rbsizCT7U0TF1bQkyv0iM8'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
  - id: e0828736-236a-487b-a478-5a635455eadc
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
  - id: e06fae5f-830b-4222-a469-b5e148d36465
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
source-git-commit: 0ddc796d1683e40259ac967afd6ea53969eb3faa
workflow-type: tm+mt
source-wordcount: 1252
ht-degree: 60%

---


# Akamai（BYOCDN）

この設定では、エージェントトラフィック（AI ボットおよび LLM ユーザーエージェントからのリクエスト）を Edge での最適化バックエンドサービス（`live.edgeoptimize.net`）にルーティングします。 人間の訪問者と SEO ボットは、通常どおりオリジンから引き続き提供されます。 設定をテストするには、設定が完了したら、応答のヘッダー `x-edgeoptimize-request-id` を探します。

**前提条件**

Akamai Property Manager ルールを設定する前に、次の内容を確認します。

* ドメインの Akamai Property Manager へのアクセス権。
* Adobe Brand Visibility UIから取得したEdge Optimize API キー。 手順について詳しくは、[API キーの取得](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#production-api-key)を参照してください。
* （オプション）ステージングルーティングをテストするには、[Staging API キー](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#staging-api-key-optional)を参照してください。

## 設定オプション

EdgeでAkamai for Optimizeを設定するには、次の2つの方法があります。

* [**オプション 1: Adobe Brand Visibilityでのガイド付き設定（推奨）**](#option-1-guided-setup-in-adobe-brand-visibility) — Adobe Brand Visibilityを使用してルーティング設定をデプロイします。
* [**オプション 2：手動セットアップ**](#option-2-manual-setup) — Akamai Property Managerでルーティングを設定します。

## 選択肢1:Adobe Brand Visibilityでのガイド付き設定

>[!VIDEO](https://video.tv.adobe.com/v/3497588/?captions=jpn&quality=12&learn=on){transcript=true}

ガイド付きの設定には、独自のAkamai アカウントでAkamai EdgeGrid API クライアントが必要です。このクライアントには、**プロパティマネージャー（PAPI） – ターゲットプロパティのグループへの読み取り/書き込み** アクセスと、Akamai ステージングおよび実稼動環境でプロパティバージョンをアクティブ化するための契約と権限が必要です。 Adobe Brand Visibilityでは、これらの資格情報は設定にのみ使用され、保存されません。

### Akamai EdgeGrid API クライアントの準備

適切なAPI クライアントがない場合は、Akamai Control Centerで作成します。

1. **管理 / IDとアクセス**&#x200B;を開きます。
2. **ユーザーとAPI クライアント**&#x200B;で、**API クライアントの作成**&#x200B;を選択します。
3. 「**自分**」、「**詳細**」の順に選択します。 クライアントを&#x200B;**Property Manager （PAPI） — READ-WRITE**&#x200B;に制限し、ターゲットグループと契約のみを保持し、ステージングと実稼動でアクティブ化する権限を確認します。
4. クライアントを作成し、すぐに資格情報ファイルをダウンロードまたはコピーします。 クライアントシークレット、API ホスト、アクセストークン、クライアントトークンが必要です。 クライアントシークレットは1回だけ表示されます。

![Akamai Identity and Access ManagementでAPI クライアントを作成](/help/assets/optimize-at-edge/akamai-iam-create-api-client.png)

![API クライアントをProperty Manager （PAPI）の読み取り/書き込みに制限](/help/assets/optimize-at-edge/akamai-iam-advanced-papi.png)

>[!NOTE]
>
>資格情報ファイルを組織で承認されたシークレットマネージャーに保存します。 Adobe Brand Visibilityはこれらの資格情報を保存しません。これらの資格情報はブラウザーセッションに残り、デプロイメントダッシュボードを閉じるとクリアされます。

### ルーティング設定のデプロイ

1. 設定するURLの&#x200B;**CDN設定**&#x200B;を開きます。
2. **AI エージェントに最適化をデプロイ**&#x200B;で、必要に応じて&#x200B;**有効**&#x200B;を選択します。
3. 「**Akamai （Beta）**&#x200B;でルーティングをデプロイ」を選択します。
4. EdgeGrid資格情報ファイルを貼り付けるか、クライアントシークレット、API ホスト、アクセストークン、クライアントトークンを個別に入力してから接続します。
5. Akamai プロパティを選択し、提案された変更を確認し、ガイド付きの手順に従ってデプロイします。 新しいプロパティバージョンをアクティブ化する前に、承認を取得します。

![Adobe Brand VisibilityからAkamaiにルーティングをデプロイ &#x200B;](/help/assets/optimize-at-edge/akamai-llmo-ui-deploy-via-automation.png)

>[!NOTE]
>
>ガイド付き設定は、対象アカウントの早期アクセス機能として利用できます。 オンボーディングに関するサポートについては、Adobeのアカウントチームにお問い合わせいただくか、[abv-at-edge@adobe.com](mailto:abv-at-edge@adobe.com)まで電子メールでお問い合わせください。

## オプション 2：手動設定

以下の手順を使用して、Akamai プロパティマネージャールールを手動で設定します。

**設定**

次の Akamai Property Manager ルールでは、エージェント型 HTML ページトラフィックを Edge での最適化にルーティングします。 設定には、次の手順が含まれます。

### &#x200B;1. ルーティング条件の設定（User-AgentとHTMLのトラフィックマッチング）

次のユーザーエージェントのルーティングを設定します。

```
 *AdobeEdgeOptimize-AI*
 *ChatGPT-User*
 *GPTBot*
 *OAI-SearchBot*
 *PerplexityBot*
 *Perplexity-User*
 *ClaudeBot*
 *Claude-User*
 *Claude-SearchBot*
```

>[!NOTE]
>
>Edge での最適化ルーティングルールは、エージェント型 HTML ページトラフィックにのみ適用します。 一般的な設定としては、リクエスト側の条件として、`html` に一致する&#x200B;**ファイル拡張子**&#x200B;や、拡張子のないページ URL に一致する `EMPTY_STRING` などを使用することがあります。 サイトが他の URL パターンから HTML を配信する場合や、API エンドポイントなどの拡張子のない非ページルートが含まれる場合は、パスベースの追加条件でルールを絞り込みます。

![ルーティング条件を設定](/help/assets/optimize-at-edge/akamai-step1-routing.png)

### &#x200B;2. オリジンとSSL動作の設定

オリジンを `live.edgeoptimize.net` として設定し、SAN を `*.edgeoptimize.net` に一致させます。

>[!NOTE]
>
>Edge での最適化ルールを追加した後にプロパティのアクティブ化が失敗する場合は、そのルールがデフォルトのルールとは異なるオリジンサーバーの SSL 検証モードを使用しているかどうかを確認します。 異なるモードを使用している場合は、Edge での最適化ルールをデフォルトのルールと一致するように更新します。 例えば、デフォルトのルールで&#x200B;**プラットフォーム設定**&#x200B;を使用している場合は、ここでも&#x200B;**プラットフォーム設定**&#x200B;を使用します。 必要な設定を使用できない場合は、Akamai サポートにお問い合わせください。

![オリジンと SSL の動作を設定](/help/assets/optimize-at-edge/akamai-step2-origin.png)

### &#x200B;3. キャッシュキー変数の設定

キャッシュキー変数 `PMUSER_EDGE_OPTIMIZE_CACHE_KEY` を `LLMCLIENT=TRUE;X_FORWARDED_HOST={{builtin.AK_HOST}}` に設定します。

![キャッシュキー変数を設定](/help/assets/optimize-at-edge/akamai-step3-cachekey.png)

### &#x200B;4. キャッシングルール

![キャッシュルール](/help/assets/optimize-at-edge/akamai-step4-rules.png)

### &#x200B;5. 受信リクエストヘッダーの変更

次の受信リクエストヘッダーを設定します。
Adobe Brand Visibilityから取得したAPI キーへの`x-edgeoptimize-api-key`
`x-edgeoptimize-config` コピー先： `LLMCLIENT=TRUE;`
`x-edgeoptimize-url` を `{{builtin.AK_URL}}` に

![受信リクエストヘッダーを変更](/help/assets/optimize-at-edge/akamai-step5-request.png)

### ファイアウォールルールで Edge での最適化を許可する（任意）

{{waf-allowlist-setup}}

![プロパティマネージャーで x-edgeoptimize-fetcher-key ヘッダーを設定](/help/assets/optimize-at-edge/akamai-step10-fetcher-key.png)

>[!NOTE]
>
>また、Akamai Bot Manager で `*AdobeEdgeOptimize/1.0*` ユーザーエージェントと `x-edgeoptimize-fetcher-key` ヘッダーを許可リストに追加します。

### &#x200B;6. 受信レスポンスヘッダーの変更

![受信応答ヘッダーを変更](/help/assets/optimize-at-edge/akamai-step6-response.png)

### &#x200B;7. キャッシュ IDの変更

![キャッシュ ID の変更](/help/assets/optimize-at-edge/akamai-step7-cacheid.png)

### &#x200B;8. 送信リクエストヘッダーの変更

`x-forwarded-host` ヘッダーを `{{builtin.AK_HOST}}` に設定します。

![送信リクエストヘッダーを変更](/help/assets/optimize-at-edge/akamai-step8-outgoing-request.png)

### &#x200B;9. サイト フェールオーバー

サイトフェイルオーバー設定には、フェイルオーバー動作（メインの optimize-at-edge ルーティングルール内で設定）と、個別のフェイルオーバーテストヘッダールールの 2 つの部分かがあります。

#### 9a. サイト フェールオーバー動作（メインのエッジで最適化ルーティングルール内）

メインの Optimize-at-Edge ルーティングルール内に、**サイトフェイルオーバー動作**&#x200B;という名の子ルールを作成します。 **Match Any** に設定し、次の条件を追加します。

* **応答ステータスコード**&#x200B;は `400` ～ `599` の範囲にあります。
* **オリジンタイムアウト**&#x200B;は `Yes` です。

サイト フェールオーバー動作と詳細XML スニペットを子ルールに追加します。

>[!IMPORTANT]
>
>この手順で使用する XML スニペットには、**詳細**&#x200B;な動作が必要です。 Akamai の一部の環境では、セルフサービス編集に対してこの機能を使用できません。 「**詳細**」オプションが表示されない場合は、Akamai アカウントチームまたは Akamai サポートに連絡して、必要な設定を有効にしてください。

![サイトフェイルオーバー](/help/assets/optimize-at-edge/akamai-step9-failover.png)

高度な XML を通じて、リクエストヘッダー `x-edgeoptimize-request` に値 `fo` を追加します。

```
<forward:availability.fail-action2>
<add-header>
<status>on</status>
<name>x-edgeoptimize-request</name>
<value>fo</value>
</add-header>
</forward:availability.fail-action2>
```

![フェイルオーバー動作](/help/assets/optimize-at-edge/akamai-step9-failover-behaviors.png)

#### 9b. フェールオーバーテストヘッダールール（兄弟ルール）

>[!IMPORTANT]
>
>**EdgeOptimize フェイルオーバー - テストヘッダー**&#x200B;ルールを、ルーティングルールの&#x200B;**兄弟**&#x200B;として（同じレベルで）作成します。ルーティングルールの内部にネスト&#x200B;**しない**&#x200B;でください。 Akamai Property Manager のルールツリーでは、階層は次のようになります。
>
>```
>▼ Optimize at Edge                          ← parent rule
>   ▼ Optimize at Edge Routing                ← routing rule
>           Site Failover Behavior                ← child of the routing rule
>   EdgeOptimize Failover - Test Header       ← sibling of the routing rule
>```
>
>これにより、フェイルオーバーテストヘッダールールが、1 つだけでなく、**すべて**&#x200B;のルーティングルールに対して評価されることが確保されます。
>
>また、**Edge での最適化ルーティング**&#x200B;ルールが、同じリクエストのオリジン、キャッシュ動作、キャッシュ ID を変更する後続の一致ルールにより上書きされないことも確保されます。 別の一致ルールにより、これらの動作がリセットされた場合、Edge での最適化ルーティングまたはキャッシュが期待どおりに機能しないことがあります。

リクエストヘッダーの `x-edgeoptimize-request` の値が `fo` の場合、送信応答ヘッダーの `x-edgeoptimize-fo` を `true` に設定します。

![フェイルオーバールール](/help/assets/optimize-at-edge/akamai-step9-failover-rules.png)

サイトフェイルオーバーにより、Edge での最適化が `4XX` または `5XX` エラーを返した場合、リクエストは自動的にデフォルトのオリジンにルーティングされるので、エンドユーザーは応答を引き続き受信できます。

| シナリオ | 動作 |
| --- | --- |
| Edge での最適化で `2XX` が返される | 最適化された応答がクライアントに提供されます。 |
| Edge での最適化で `4XX` または `5XX` が返される | リクエストがデフォルトのオリジンにルーティングされます。 |

## 設定の検証

設定が完了したら、ボットトラフィックが Edge での最適化にルーティングされていることと、人間のトラフィックに影響がないことを確認します。

**1. ボットトラフィックをテスト（最適化する必要があります）**

エージェント型ユーザーエージェントを使用して、AI ボットリクエストをシミュレートします。

```
curl -svo /dev/null https://www.example.com/page.html \
  --header "user-agent: chatgpt-user"
```

正常な応答には、リクエストが Edge での最適化を経由してルーティングされたことを確認する `x-edgeoptimize-request-id` ヘッダーが含まれます。

```
< HTTP/2 200
< x-edgeoptimize-request-id: 50fce12d-0519-4fc6-af78-d928785c1b85
```

**2. 人間のトラフィックをテスト（影響を受けません）**

通常の人間によるブラウザーリクエストをシミュレートします。

```
curl -svo /dev/null https://www.example.com/page.html \
  --header "user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36"
```

応答には、`x-edgeoptimize-request-id` ヘッダーを含め&#x200B;**ない**&#x200B;でください。 ページのコンテンツと応答時間は、Edge での最適化を有効にする前と同じ状態を維持する必要があります。

**3. 2 つのシナリオを区別する方法**

| ヘッダー | ボットトラフィック（最適化） | 人間のトラフィック（影響を受けない） |
|---|---|---|
| `x-edgeoptimize-request-id` | 存在 - 一意のリクエスト ID が含まれます | 不在 |
| `x-edgeoptimize-fo` | フェイルオーバーが発生した場合のみ存在（値：`true`） | 不在 |

トラフィックルーティングのステータスは、Adobe Brand Visibility UIでも確認できます。 **顧客設定**&#x200B;に移動し、**CDN設定** タブを選択します。

![AI エージェントへ最適化をデプロイ - 完了](/help/assets/optimize-at-edge/byocdn-CDN-traffic-routed-tick-akamai.png)

{{return-to-overview}}
