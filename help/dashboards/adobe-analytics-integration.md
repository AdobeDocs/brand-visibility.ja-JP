---
title: Adobe Analytics との統合
description: Adobe Analytics を Adobe Brand Visibility に接続して、リファラルトラフィックダッシュボードで AI を活用した検索、サイトエンゲージメント、ビジネス成果を測定する方法について説明します。
feature: Referral Traffic
autotag-review: '2026-07-15T16:46:49.693Z'
TQID: 'https://experienceleague.adobe.com/H0p8HV2bf1KuKYqF1ByAF2BpGlb4YScsWDQU5mMkTRY'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: e69d5a42-0217-4ca5-9396-a9a826a170da
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 080ca6ca28d213a151ce524f7fb4056ea0e57c9e
workflow-type: tm+mt
source-wordcount: '1175'
ht-degree: 100%
---

# Adobe Analytics との統合

Adobe Analytics との統合により、Adobe Brand Visibility と組織の Adobe Analytics データを接続し、AI を活用した検索が実際の web サイトのエンゲージメントやビジネス成果にどのようにつながっているかを測定できます。 統合プロセスが完了すると、データは「**ビジネスへの影響**」タブの&#x200B;**リファラルトラフィック**&#x200B;ダッシュボードに表示されます。

分析データと AI での可視性に関するインサイトを関連付けることで、Adobe Brand Visibility では次の項目を追跡できます。

* AI が参照したページでのユーザーエンゲージメント。
* AI 検出ジャーニーに関連したコンバージョンシグナル。
* GEO 最適化のパフォーマンスへの影響。

この統合により、AI 可視性測定とビジネスパフォーマンス分析の間のギャップが埋められます。 チームは、AI の応答でブランドが表示される場所のみでなく、ユーザーが到着した後に発生する内容も確認できるようになりました。

## 利用条件 {#availability}

>[!IMPORTANT]
>
>Adobe Analytics との統合は、有料の Adobe Brand Visibility オファーに含まれています。 無料体験版を使用しているお客様は、有料オファーにアップグレードするまで Adobe Analytics に接続できません。

## リファラルトラフィックダッシュボードへの Adobe Analytics の接続 {#connect}

接続フローは、[リファラルトラフィック](/help/dashboards/referral-traffic.md)ダッシュボードから次のように開始されます。

### 事前準備 {#before-you-start}

* Adobe Analytics との統合には、有料の Adobe Brand Visibility オファーが必要です。
* 設定するサイトと同じ IMS 組織内の Adobe Analytics にアクセスできるアドビアカウントでログインします。
* Adobe Analytics の製品アクセス権には、接続するレポートスイートへのアクセス権が含まれている必要があります。
* Adobe Brand Visibility で設定を管理する権限が必要です。

Adobe Developer Console プロジェクトを作成したり、テクニカルアカウント、クライアント ID、クライアントシークレットを指定したりする必要はありません。 Adobe Brand Visibility は、既存のアドビログイン情報を使用して、すでにアクセス権のある Adobe Analytics の会社とレポートスイートを検出します。

1. [リファラルトラフィック](/help/dashboards/referral-traffic.md)ダッシュボードを開きます。 デフォルトのビューは&#x200B;**トラフィックインサイト**&#x200B;です。

1. 「**ビジネスへの影響**」タブを選択します。 Analytics プロバイダーが接続されていない場合は、**ビジネスへの影響を確認に接続**&#x200B;というバナーが **Analytics に接続**&#x200B;と共に表示されます。

   ![接続してビジネスへの影響を確認のバナーが表示されたリファラルトラフィックの「ビジネスへの影響」タブ](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. 「**Analytics に接続**」を選択すると、**ブランド管理／Analytics** に自動的に移動します。 Analytics プロバイダーピッカーで、「**Adobe Analytics に接続**」を選択します。

   ![ブランド管理の Analytics プロバイダーピッカー（Adobe Analytics、Google Analytics 4、Customer Journey Analytics）](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. 「**Adobe Analytics に接続**」を選択します。 プロンプトが表示された場合は、サイトの IMS 組織および Adobe Analytics レポートスイートへのアクセス権を持つアドビアカウントでログインします。

   ![「Adobe Analytics に接続」ボタンが表示された Adobe Analytics の接続手順](/help/dashboards/assets/brands-management-analytics-connect.png)

1. アカウントで複数の Adobe Analytics 会社を利用できる場合は、必要なレポートスイートを所有する会社を選択し、「**続行**」を選択します。 対象となる会社が 1 社のみの場合、Adobe Brand Visibility ではこの手順はスキップされます。

   ![利用可能な会社が表示された Adobe Analytics の会社ピッカー](/help/dashboards/assets/brands-management-analytics-choose-company.png)

1. 提案された&#x200B;**レポートスイート**&#x200B;と&#x200B;**ページ URL ディメンション**&#x200B;を確認し、「**保存して有効化**」を選択します。 次の点に注意してください。

   * Adobe Brand Visibility では、可能な場合は推奨値があらかじめ選択されています。どちらの選択も変更できます。
   * 標準の&#x200B;**ページ**&#x200B;ディメンションがデフォルトで使用されます。
   * 別のレポートスイートを選択すると、Adobe Brand Visibility はそのレポートスイートで利用可能なページディメンションのオプションを読み込みます。

   ![「保存して有効化」が表示されたレポートスイートとページ URL ディメンションの確認画面](/help/dashboards/assets/brands-management-analytics-review-settings.png)

1. 保存すると、設定に&#x200B;**接続済み**&#x200B;ステータスが表示されます。 **リファラルトラフィックダッシュボードに移動**&#x200B;を使用すると、リファラルトラフィックダッシュボードに戻ることができます。 「**ビジネスへの影響**」タブの&#x200B;**リファラルトラフィック**&#x200B;では、ステータスが **Adobe Analytics に接続済み**&#x200B;と表示されます。

   ![接続済みステータス、レポートスイート、ページ URL ディメンションが表示された Adobe Analytics の設定](/help/dashboards/assets/brands-management-analytics-connected.png)

### 会社またはレポートスイートが表示されない場合 {#troubleshooting}

接続フローには、ログインしているユーザーが Adobe Analytics ですでに持っているアクセス権が反映されます。追加のアクセス権が付与されることはありません。

* 正しいアドビアカウントと IMS 組織でログインしていることを確認します。
* Adobe Analytics の製品管理者またはシステム管理者に、製品の割り当て、製品プロファイルの権限、レポートスイートへのアクセス権を確認するよう依頼します。
* アクセス権を変更した後、必要に応じてログアウトして再度ログインし、「**Adobe Analytics に接続**」をもう一度選択します。

### 接続後 {#after-connect}

* Adobe Brand Visibility は、**過去 4 週間の完全なカレンダー週**&#x200B;と&#x200B;**現在のカレンダー週の現時点まで**&#x200B;のデータを遡って取得します。
* バックフィル後、データは&#x200B;**前日全体**&#x200B;のデータを取得して&#x200B;**毎日**&#x200B;更新されます。

>[!NOTE]
>
>バックフィルには数時間かかる場合があります。

## ビジネスへの影響を表示

AI での可視性は、ほんの一部にすぎません。 最適化の取り組みがビジネス成果につながっているかどうかを把握するには、訪問者がサイトにアクセスした後に何が起きているかを知る必要があります。

このビデオでは、**ビジネスへの影響**&#x200B;ビューを紹介します。このビューは、Adobe Brand Visibility と Adobe Analytics を組み合わせることで、AI 経由のトラフィックがエンゲージメント、コンバージョン、収益にどのようにつながっているかを可視化し、AI を活用する真の価値を測定できるようにします。

>[!VIDEO](https://video.tv.adobe.com/v/3492506/?captions=jpn&learn=on){transcript=true}

## 仕組み {#how-it-works}

### 設定

設定時に、Adobe Brand Visibility が Adobe Analytics のデータ取り込みに使用するレポートスイートとページディメンションを定義します。 ページディメンションは、レポートスイートに応じて、標準 `variables/page` マッピングまたはカスタム `eVar` のいずれかになります。

### LLM トラフィックの識別方法

LLM で発生したトラフィックは、Adobe Analytics の[リファラータイプ - 対話型 AI ツール](https://experienceleague.adobe.com/ja/docs/analytics/components/dimensions/referrer-type#conversational-ai-tools)を使用して特定されます。

### 取り込まれたデータ {#data-ingested}

次のデータは、Adobe Brand Visibility によって取り込まれます。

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

### Adobe Brand Visibility によるこのデータの使用方法

このデータセットは、Adobe Brand Visibility で次のインサイトを提供するのに使用されます。

* ページレベルの LLM トラフィックパフォーマンス。
* LLM ソース間のリファラーパフォーマンス。
* 地域とデバイスレベルのトレンド。
* ダウンストリームのコマースの成果。

## よくある質問 {#faq}

Q：Adobe Analytics との統合は、体験版期間中も使用できますか？

いいえ。 統合は、Adobe Brand Visibility の有料顧客のみが使用できます。

Q：どのようなデータが収集または保存されますか？

上記の[取り込まれたデータ ](#data-ingested)の章を参照してください。 Adobe Brand Visibility は、未加工のヒットレベルデータではなく、組織によって承認された Adobe Analytics API から取得した集計指標を使用します。

Q：データはどのように取り込まれますか？

組織は、Adobe Brand Visibility が Adobe Analytics API にクエリを実行することを承認します。 LLM ソースに沿ったリファラルトラフィックは、これらの API を通じて消費されます。

Q：データが更新される頻度はどれくらいですか？

データは&#x200B;**毎日**&#x200B;更新されます（バックフィル完了後の前日まで）。

Q：未加工のヒットレベルデータは Adobe Brand Visibility に保存されますか？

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
