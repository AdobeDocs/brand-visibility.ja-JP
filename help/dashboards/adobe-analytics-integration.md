---
title: Adobe Analytics との統合
description: Adobe AnalyticsとAdobe Brand Visibilityを連携して、AIを活用してサイトの発見、エンゲージメント、ビジネス成果を測定する方法を、リファラルトラフィックダッシュボードで説明します。
feature: Referral Traffic
autotag-review: '2026-07-15T16:46:49.693Z'
TQID: 'https://experienceleague.adobe.com/H0p8HV2bf1KuKYqF1ByAF2BpGlb4YScsWDQU5mMkTRY'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
subfeature_v2:
  - id: e69d5a42-0217-4ca5-9396-a9a826a170da
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
topic_v2:
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
source-git-commit: 080ca6ca28d213a151ce524f7fb4056ea0e57c9e
workflow-type: tm+mt
source-wordcount: 1175
ht-degree: 43%

---


# Adobe Analytics との統合

Adobe Analyticsとの連携により、Adobe Brand Visibilityと自社のAdobe Analyticsデータを連携し、AIを活用した発見が、web サイトの実際のエンゲージメントとビジネスの成果にどのように結びつくのかを測定できます。 統合プロセスが完了すると、データは「**ビジネスへの影響**」タブの&#x200B;**リファラルトラフィック**&#x200B;ダッシュボードに表示されます。

Adobe Brand Visibilityは、分析データとAIの可視化インサイトをリンクさせることで、次のことを追跡するのに役立ちます。

* AI が参照したページでのユーザーエンゲージメント。
* AI 検出ジャーニーに関連したコンバージョンシグナル。
* GEO 最適化のパフォーマンスへの影響。

この統合により、AI 可視性測定とビジネスパフォーマンス分析の間のギャップが埋められます。 チームは、AI の応答でブランドが表示される場所のみでなく、ユーザーが到着した後に発生する内容も確認できるようになりました。

## 対象 {#availability}

>[!IMPORTANT]
>
>Adobe Analyticsとの連携は、Adobe Brand Visibilityの有料オファーに含まれています。 無料体験版を使用しているお客様は、有料オファーにアップグレードするまで Adobe Analytics に接続できません。

## リファラルトラフィックダッシュボードへの Adobe Analytics の接続 {#connect}

接続フローは、[リファラルトラフィック](/help/dashboards/referral-traffic.md)ダッシュボードから次のように開始されます。

### 開始する前に {#before-you-start}

* Adobe Analyticsとの連携には、有料のAdobe Brand Visibility オファーが必要です。
* 設定しているサイトと同じIMS組織内のAdobe AnalyticsにアクセスできるAdobe アカウントでログインします。
* Adobe Analytics製品へのアクセスには、接続するレポートスイートを含める必要があります。
* Adobe Brand Visibilityで設定を管理するには、権限が必要です。

Adobe Developer Console プロジェクトを作成したり、テクニカルアカウント、クライアント ID、またはクライアントシークレットを指定したりする必要はありません。 Adobe Brand Visibilityでは、既存のAdobe ログインを使用して、既にアクセスできるAdobe Analytics会社とレポートスイートを見つけます。

1. [リファラルトラフィック](/help/dashboards/referral-traffic.md)ダッシュボードを開きます。 デフォルトのビューは&#x200B;**トラフィックインサイト**&#x200B;です。

1. 「**ビジネスへの影響**」タブを選択します。 Analytics プロバイダーが接続されていない場合は、**ビジネスへの影響を確認に接続**&#x200B;というバナーが **Analytics に接続**&#x200B;と共に表示されます。

   ![リファラルトラフィック、「Business Impact」タブ、「Connect to See Business Impact」バナー](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. **Analyticsに接続**&#x200B;を選択すると、自動的に&#x200B;**Brands Management > Analytics**&#x200B;にルーティングされます。 Analytics Provider ピッカーで、**Connect Adobe Analytics**&#x200B;を選択します。

   ![Adobe Analytics、Google Analytics 4およびCustomer Journey Analyticsを含むBrands ManagementのAnalytics Provider ピッカー](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. 「**Adobe Analyticsと接続**」を選択します。 プロンプトが表示されたら、サイトのIMS組織およびAdobe Analytics レポートスイートにアクセスできるAdobe アカウントでログインします。

   ![Adobe Analyticsへの接続ステップと「Adobe Analyticsに接続」ボタン &#x200B;](/help/dashboards/assets/brands-management-analytics-connect.png)

1. アカウントを通じて複数のAdobe Analytics会社を利用できる場合は、必要なレポートスイートを所有する会社を選択し、**続行**&#x200B;を選択します。 対象となる企業が1社しかない場合、Adobe Brand Visibilityはこの手順をスキップします。

   ![使用可能な企業を表示するAdobe Analyticsの会社選択](/help/dashboards/assets/brands-management-analytics-choose-company.png)

1. **レポートスイート**&#x200B;と&#x200B;**ページ URL Dimension**&#x200B;を提案を確認し、**保存して有効**&#x200B;を選択します。 次の点に注意してください。

   * Adobe Brand Visibilityでは、可能な限り推奨値を事前に選択します。どちらの選択範囲も変更できます。
   * 標準の&#x200B;**ページ** ディメンションがデフォルトとして使用できます。
   * 別のレポートスイートを選択した場合、Adobe Brand Visibilityはそのスイートで使用可能なページディメンションオプションを読み込みます。

   ![保存と有効化](/help/dashboards/assets/brands-management-analytics-review-settings.png)を使用したレポートスイートとページ URL ディメンションのレビュー画面

1. 保存後、設定に&#x200B;**Connected** ステータスが表示されます。 **リファラルトラフィックダッシュボードに移動**&#x200B;を使用すると、リファラルトラフィックダッシュボードに戻ることができます。 「**ビジネスへの影響**」タブの&#x200B;**リファラルトラフィック**&#x200B;では、ステータスが **Adobe Analytics に接続済み**&#x200B;と表示されます。

   ![接続済みステータス、レポートスイート、ページ URL ディメンションを表示するAdobe Analytics設定](/help/dashboards/assets/brands-management-analytics-connected.png)

### 会社またはレポートスイートがない場合 {#troubleshooting}

接続フローは、サインインユーザーの既存のAdobe Analytics アクセスを反映します。追加のアクセス権は付与されません。

* 正しいAdobe アカウントとIMS組織でログインしていることを確認します。
* Adobe Analyticsの製品管理者またはシステム管理者に、製品の割り当て、製品プロファイルの権限、レポートスイートへのアクセス権の確認を依頼します。
* アクセスの変更が完了したら、ログアウトして必要に応じて再度ログインし、**Adobe Analyticsとつながる**&#x200B;をもう一度選択します。

### 接続後 {#after-connect}

* Adobe Brand Visibilityでは、最後の4つの完全なカレンダー週&#x200B;**と、現在のカレンダー週**&#x200B;から日付&#x200B;**までをバックフィルします。**
* バックフィル後、データは&#x200B;**前日全体**&#x200B;のデータを取得して&#x200B;**毎日**&#x200B;更新されます。

>[!NOTE]
>
>バックフィルには数時間かかる場合があります。

## ビジネスへの影響を実際に見る

AIによる可視化は、ストーリーの一部にすぎません。 最適化の取り組みが業績を上げているかどうかを把握するには、訪問者がサイトを訪問した後に何が起こるのかを知る必要があります。

このビデオでは、Adobe Brand VisibilityとAdobe Analyticsを組み合わせた&#x200B;**ビジネス インパクト** ビューを紹介します。このビューでは、AIが参照したトラフィックがどのようにエンゲージメント、コンバージョン、収益に変換されるのかを示し、AI プレゼンスの真の価値を測定するのに役立ちます。

>[!VIDEO](https://video.tv.adobe.com/v/3492506/?captions=jpn&learn=on){transcript=true}

## 仕組み {#how-it-works}

### 設定

設定時に、Adobe Brand VisibilityがAdobe Analyticsの取り込みに使用するレポートスイートとページディメンションを定義します。 ページディメンションは、レポートスイートに応じて、標準 `variables/page` マッピングまたはカスタム `eVar` のいずれかになります。

### LLM トラフィックの特定方法

LLM で発生したトラフィックは、Adobe Analytics の[リファラータイプ - 対話型 AI ツール](https://experienceleague.adobe.com/ja/docs/analytics/components/dimensions/referrer-type#conversational-ai-tools)を使用して特定されます。

### 取り込まれたデータ {#data-ingested}

次のデータは、Adobe Brand Visibilityによって取り込まれます。

**ディメンション**

* リファラードメイン
* リファラータイプ
* Country
* デバイスタイプ
* 選択されたページディメンション

**指標**

* ページビュー
* 訪問回数
* 訪問者数
* エントリ数
* 終了数
* バウンス
* 単一ページ訪問数
* 滞在時間
* 買い物かご数
* 買い物かごへの追加数
* 買い物かごからの削除数
* 買い物かご表示数
* チェックアウト回数
* 注文件数
* 売上高
* 購入点数

### Adobe Brand Visibilityによるデータの活用

このデータセットは、次のようなAdobe Brand Visibilityのインサイトを強化します。

* ページレベルの LLM トラフィックパフォーマンス。
* LLM ソース間のリファラーパフォーマンス。
* 地域とデバイスレベルのトレンド。
* ダウンストリームのコマースの成果。

## よくある質問 {#faq}

Q：Adobe Analytics との統合は、体験版期間中も使用できますか？

いいえ。 統合は、有料のAdobe Brand Visibilityのお客様のみが利用できます。

Q：収集または保存されるデータは何ですか？

上記の[取り込まれたデータ &#x200B;](#data-ingested)の章を参照してください。 Adobe Brand Visibilityは、生のヒットレベルのデータではなく、自社が承認したAdobe Analytics APIから集約された指標で動作します。

Q：データはどのように取り込まれますか？

Adobe Analytics APIのクエリを実行する権限をAdobe Brand Visibilityに付与しています。 LLM ソースに沿ったリファラルトラフィックは、これらの API を通じて消費されます。

Q：データが更新される頻度はどれくらいですか？

データは&#x200B;**毎日**&#x200B;更新されます（バックフィル完了後の前日まで）。

質問：生のヒットレベルのデータはAdobe Brand Visibilityに保存されますか？

いいえ。 トラフィックのパターンやトレンドを把握するには、**集計済み**&#x200B;指標のみが使用されます。

Q：完全な URL、クエリ文字列またはページコンテンツは保存されますか？

選択したページディメンションに使用される完全な URL を取り込むことができます。クエリ文字列とページコンテンツは、この統合では取り込まれません。

Q：ユーザーID （ECID、IP アドレス、Cookie ID）は保存されますか？

いいえ。

Q：データが保持される期間はどれくらいですか？

保持ポリシーは進化する場合があることに留意してください。 現在、データは無期限に保存されます。

Q：データは転送中および保存時に暗号化されていますか？

現在、データは保存時ではなく転送中に暗号化されます。 今後のアップデートで変更される場合があります。

Q：履歴データはバックフィルされますか？

はい。 設定が正常に完了すると、過去 4 週間の完全なカレンダー週と現在のカレンダー週がバックフィルされます。 [接続後](#after-connect)も参照してください。
