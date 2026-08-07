---
title: Google Analyticsとの連携
description: Google Analytics 4とAdobe Brand Visibilityを連携させて、AIを活用してサイトの発見、エンゲージメント、ビジネス成果を測定する方法を、リファラルトラフィックダッシュボードで説明します。
feature: Referral Traffic
autotag-review: '2026-07-15T17:51:53.586Z'
TQID: 'https://experienceleague.adobe.com/SvWn3W6hpVsWNzfWdJFvPs94lwlKX4ufjjcXKM-6xIc'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
subfeature_v2:
  - id: f5a6cbd1-8a9a-4c79-a6db-ba46537f516e
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: 1205
ht-degree: 13%

---


# Google Analyticsとの連携

Google Analytics 4 （GA4）との統合により、Adobe Brand Visibilityと自社のGA4 データを連携できます。これにより、ChatGPT、Gemini、Copilot、Claude、Perplexityなどのプラットフォームで、AIを利用してインサイトの発見がどのように実際のweb サイトのエンゲージメントとビジネス成果に結びついているのかを測定できます。 GA4 プロパティを接続すると、Adobe Brand VisibilityはGA4属性のリファラルトラフィック、エンゲージメント、コンバージョンの指標をそれらのソースに引き出し、**リファラルトラフィック** ダッシュボードの&#x200B;**ビジネスへの影響** タブに表示します。

>[!IMPORTANT]
>
>GA4との連携は、有料のAdobe Brand Visibilityオファーに含まれています。 無料トライアルを利用しているお客様は、有料オファーにアップグレードするまで、GA4に接続できません。

## 事前準備 {#before-you-begin}

必要な接続を完了するには：

* 接続するGA4 プロパティで&#x200B;**ビューア**&#x200B;以上のアクセス権を持つGoogle アカウント。 プロパティレベルのアクセスは、**管理者/ プロパティアクセス管理**&#x200B;の下のGoogle Analyticsで管理されます。
* Adobe Brand Visibilityで設定を管理する権限（そうでない場合、「接続」ボタンは表示されますが無効になります）。
* Adobe Brand Visibility オリジンからのポップアップを許可するブラウザー – Googleのサインインステップが新しいタブで開きます。

Google Cloud プロジェクトを作成する、サービスアカウントを生成する、JSON キーをアップロードする、またはプロパティ IDを入力する必要は&#x200B;**ありません**。 Adobe Brand Visibilityは、Googleの標準のOAuth同意画面を通じて接続を仲介します。

## リファラルトラフィックダッシュボードにGA4を接続する {#connect}

接続フローは、[リファラルトラフィック](/help/dashboards/referral-traffic.md)ダッシュボードから次のように開始されます。

1. Adobe Brand Visibilityで&#x200B;**リファラルトラフィック**&#x200B;を開きます。

1. 「**ビジネスへの影響**」タブを開きます。

   ![リファラルトラフィック、「Business Impact」タブ、「Connect to See Business Impact」バナー](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. **Analyticsに接続**&#x200B;を選択すると、自動的に&#x200B;**Brands Management > Analytics**&#x200B;にルーティングされます。 Analytics Provider ピッカーで、**Connect Google Analytics 4**&#x200B;を選択します。

   ![Adobe Analytics、Google Analytics 4およびCustomer Journey Analyticsを含むBrands ManagementのAnalytics Provider ピッカー](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. 「**アカウントを接続**」を選択します。 Googleのログイン画面に新しいブラウザータブが開きます。

1. 接続するGA4 プロパティにアクセスできるGoogle アカウントでログインします。 Googleでプロンプトが表示されたら、`See and download your Google Analytics data`権限（`analytics.readonly` スコープ）を承認します。

1. GoogleからAdobe Brand Visibilityに戻り、アカウントがアクセスできるGA4 プロパティの一覧が表示されます。 接続して送信するプロパティを選択します。

1. 「Adobe Brand Visibility」タブに戻ります。 「Analytics」タブは、完了した接続を自動的に検出し、GA4 カードに&#x200B;**Connected** ステータスが表示されます。

### 接続後 {#after-connect}

GA4をAdobe Brand Visibilityに接続すると、次のことが行われます。

* Adobe Brand Visibilityでは、最後の4つの完全なカレンダー週&#x200B;**と、現在のカレンダー週**&#x200B;から日付&#x200B;**までをバックフィルします。**
* バックフィル後、データは&#x200B;**前日全体**&#x200B;のデータを取得して&#x200B;**毎日**&#x200B;更新されます。

>[!NOTE]
>
>バックフィルには数時間かかる場合があります。 ビジネス影響ダッシュボードは、データが到着するにつれて段階的に入力され始めます。バックフィルの実行中にアクションは必要ありません。

再接続する場合（例えば、Google アカウントまたはGA4 プロパティのいずれかを切り替える場合）、現在のカレンダー週のみが再度埋め戻され、既に読み込まれている前の週が保持されます。

## 仕組み {#how-it-works}

### 接続モデル

この統合では、Googleの標準OAuth 2.0 ユーザー委任フローを使用します。 Adobe Brand Visibilityは、選択したGA4 プロパティを対象とした更新トークンを保存します。このトークンを使用すると、Adobe Brand Visibilityアカウントから削除するまで、Googleが代わりに（読み取り専用アクセスで） GA4 Data APIを呼び出すことができます。

### LLM トラフィックの特定方法

Adobe Brand Visibilityは、GA4自体がLLM プラットフォームに属性を持つセッションに対してのみGA4にリクエストします。 今日は、`sessionSourceMedium`が`chatgpt`、`gemini.google.com`、`copilot.microsoft.com`、`claude`または`perplexity`のいずれかに一致するセッションです。 サポートされているLLM ソースのリストは、Adobeによって管理され、時間の経過とともに拡張される可能性があります。

### 取り込まれたデータ {#data-ingested}

毎日のプルごとに、次の内容を含む集計レポートが取得されます。

**ディメンション**

| GA4 ディメンション | AIが意味すること |
| --- | --- |
| `date` | セッションの発生日。 |
| `landingPage` | 訪問者がサイトで最初に見たページです。 |
| `countryId` | 訪問者の国（GA4のIP ジオロケーションによって決定）。 |
| `deviceCategory` | モバイル/デスクトップ/タブレット。 |
| `sessionSourceMedium` | GA4によって割り当てられたLLM ソース/メディア。 |

**指標**

| GA4指標 | AIが意味すること |
| --- | --- |
| `sessions` | バケット内のセッション数。 |
| `screenPageViews` | バケット内のページビュー。 |
| `bounceRate` | 直帰したセッションの割合。 |
| `totalPurchasers` | 個別の購入者（e コマースがGA4で設定されている場合）。 |
| `transactions` | トランザクション数（e コマースが設定されている場合）。 |
| `purchaseRevenue` | 購買収益（USD）: |
| `totalRevenue` | 総収益（USD）。 |

### Adobe Brand Visibilityによるデータの活用

このデータを使用して、Adobe Brand VisibilityのBusiness Impact ダッシュボードのページレベルのパフォーマンス、ソースの内訳、国とデバイスの分割、時間傾向を入力します。 モデルのトレーニングにデータを使用したり、テナント外で共有したりすることはありません。

### 取り込まれないもの

ユーザーID （Googleクライアント ID、IP アドレス、デバイス ID）、セッションレベルの行、イベントレベルの行、上記に記載されている以外のカスタムディメンションや指標、GA4 オーディエンスやセグメント定義はありません。

## よくある質問 {#faq}

質問：GA4統合は体験版中に利用できますか？

いいえ。 統合は、有料のAdobe Brand Visibilityのお客様のみが利用できます。

質問：Google Cloud プロジェクトまたはサービスアカウントを作成する必要がありますか？

いいえ。 接続は標準のGoogle ログインです。 Adobe Brand Visibilityは、Adobe側でGoogle OAuth クライアントを管理します。必要なのは、GA4 プロパティでビューアにアクセスできるGoogle アカウントのみです。

Q：収集または保存されるデータは何ですか？

Adobe Brand Visibilityは、生のイベントレベルのデータではなく、組織が承認したGA4 Data APIの集計指標で動作します。

Q：データはどのように取り込まれますか？

選択したプロパティのGA4 Data APIのクエリを実行する権限をAdobe Brand Visibilityに付与しています。 LLM ソースに沿ったリファラルトラフィックは、そのAPIを通じて消費されます。

Q：データが更新される頻度はどれくらいですか？

データは&#x200B;**毎日**&#x200B;更新されます（バックフィル完了後の前日まで）。

質問：生のイベントレベルのデータはAdobe Brand Visibilityに保存されますか？

いいえ。 トラフィックのパターンやトレンドを把握するには、**集計済み**&#x200B;指標のみが使用されます。

Q：完全な URL、クエリ文字列またはページコンテンツは保存されますか？

ランディングページのパスは、標準レポートの一部として取り込まれます。クエリ文字列とページコンテンツは、この統合では取り込まれません。

Q: ユーザーID （Google クライアント ID、IP アドレス、デバイス ID）は保存されますか？

いいえ。

Q：データが保持される期間はどれくらいですか？

現在、データは無期限に保存されます。

Q：データは転送中および保存時に暗号化されていますか？

現在、転送中のデータは暗号化されており、保存中のデータは暗号化されていません。 今後のアップデートで変更される場合があります。

Q：履歴データはバックフィルされますか？

はい。 設定が正常に完了すると、過去 4 週間の完全なカレンダー週と現在のカレンダー週がバックフィルされます。 [接続後](#after-connect)も参照してください。

Q：接続を解除したり、アクセスを取り消したりできますか？

はい、いつでも。 Adobe Brand VisibilityのGA4 カードから別のアカウントまたはプロパティに再接続するか、Adobe Brand Visibilityのアクセス権を[https://myaccount.google.com/permissions](https://myaccount.google.com/permissions)でGoogle アカウントから完全に取り消すことができます。 アクセスを取り消すと、新しいデータの取り込みが停止します。以前に取り込まれた集約データはAdobe Brand Visibilityに残ります。

質問：GA4 プロパティが接続されていますが、ビジネスインパクトが空です。なぜですか？

Adobe Brand Visibilityは、GA4自体がサポートされているLLM ソース/メディア（現在：ChatGPT、Gemini、Copilot、Claude、Perplexity）に属するセッションのみを取得します。 表示されているタイムウィンドウにこれらのソースからのリファラルセッションがまだGA4 プロパティに記録されていない場合、接続が正常であっても、ダッシュボードは空になります。
