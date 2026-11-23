---
title: クイックスタート
description: ブランドとドメインをオンボーディングし、体験版を有効化して、Adobe Brand Visibility（旧 LLM Optimizer）のセットアップを完了する方法について説明します。
feature: Quickstart, Onboarding
autotag-review: '2026-07-15T18:07:16.514Z'
TQID: 'https://experienceleague.adobe.com/Hp5j1st4fkfiBVKTTL-eHQX6Ovmw61-2hX2g1T8Ui8Y'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: a080bb92-ba2a-4e53-ba60-f5184d1a9e9a
    internal-label: Getting started
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: f7c00d6696d5b660bc5563a4e8d1fcfc9e534998
workflow-type: tm+mt
source-wordcount: '1366'
ht-degree: 83%
---

# クイックスタート

Adobe Brand Visibility の使用を開始するには、オンボーディングプロセスを完了します。 次に、カテゴリ、トピック、プロンプトをカスタマイズし、CDN ログ転送を設定し、完全なインサイトを得るために[ダッシュボード](/help/dashboards/dashboards-overview.md)を開きます。

>[!NOTE]
>
>LLM Optimizer は Adobe Brand Visibility へと進化し、Adobe の最適化機能と Semrush のマーケットインテリジェンスを単一のワークフローに統合しました。 お客様は、AI における可視性のギャップを把握し、オポチュニティに優先順位を付け、ブランドの可視性を向上させる最適化をデプロイするまでの一連の作業をシームレスに行えるようになりました。


## ブランド中心のエクスペリエンス {#brand-centric-experience}

デフォルトでは、顧客はオンボーディング駆動型の設定により、焦点を当てたブランドファーストのインターフェイスで開始します。 このインターフェイスでは、各組織は 1 つのアクティブなブランドから開始し、追加の推奨ブランドから選択できます。<!--Existing Adobe Brand Visibility customers will shift to this Brand Centric experience gradually.-->

## オンボーディングの概要

オンボーディングプロセスは、ドメインとブランド名のオンボーディングから開始します。 オンボーディングジャーニーの各ステップについて、Adobe Brand Visibility をできるだけ早く使い始めるヒントとともに、以下で詳しく説明します。

### Adobe Brand Visibility による公開ページへのアクセスを許可

正確なコンテンツおよび技術的なレコメンデーションを提供するには、Adobe Brand Visibility は一般公開されているページにアクセスする必要があります。 これは、安全な内部web クローラー（Spacecat/1.0 user agent）とContent AI サービスを通じて実現されます。

Content AI サービスは、公開されているコンテンツを分析して、FAQの機会、ブランド主張のファクトチェック、コンテンツのレコメンデーションなどの機能を強化するナレッジベースを構築します。

#### 必要な設定

* サイトのrobots.txt ファイルまたはbot-traffic管理ルールで`Spacecat/1.0` user agentを許可リストに追加します。
* CDN、ファイアウォール、またはボットトラフィック管理設定で、以下に示すIP アドレスとCIDR範囲を許可リストに加えるして、Adobe Brand Visibility サービスが公開ページにアクセスできるようにします。
* 公開ページがドメインまたはCDN レベルでブロックされていないことを確認します。 アクセスが制限されていると、Adobe Brand Visibilityでコンテンツを分析し、インサイトと最適化の推奨事項を生成できなくなる可能性があります。

#### 許可リストに加えるするIP アドレス

Adobe Brand Visibilityが公開コンテンツにアクセスできるようにするには、次のIP アドレスとCIDR範囲を許可リストに加えるします。

* `18.232.5.47`
* `3.94.219.54`
* `34.205.100.249`
* `44.218.57.115`
* `54.87.205.187`
* `20.14.237.169`
* `20.14.237.68`
* `20.14.237.145`
* `20.14.237.180`
* `52.138.118.227`
* `4.152.82.80/28`
* `4.153.64.32/28`
* `4.152.81.16/28`
* `4.152.81.32/28`
* `4.152.81.48/28`
* `4.152.81.64/28`
* `4.152.81.80/28`
* `4.152.81.96/28`
* `4.152.81.112/28`
* `4.152.81.128/28`
* `4.152.81.144/28`
* `4.152.81.160/28`
* `4.152.81.176/28`
* `4.152.81.192/28`
* `4.152.81.208/28`
* `4.152.81.224/28`
* `4.152.81.240/28`

#### アクセスの問題のトラブルシューティング

ダッシュボードのコンテンツの可視性が低く表示される場合、または想定される推奨事項が見つからない場合は、Adobe Brand Visibilityが公開ページにアクセスできることを確認します。アクセス制限は、不完全なインデックス作成の一般的な原因であり、FAQの機会、ブランド要求のファクトチェック、コンテンツのレコメンデーションなどの機能に影響を与える可能性があります。

また、上記の`Spacecat/1.0` ユーザーエージェントとIP アドレスが、サイトの適用可能なアクセス制御設定によって許可されていることを確認してください。

## 手順 1：ブランド名とドメインをオンボード {#step-1-onboard-your-domain}

Adobe Brand Visibility の使用を開始するには、まず体験版を有効化し（該当する場合）、ブランド名とドメインをオンボーディングします。

### 体験版のアクティブ化

アクティブ化フローは、お使いのアドビ製品によって異なります。

#### AEM Cloud のお客様

AEM Cloud のお客様は、体験版をアクティブ化するために、次のいずれかを実行できます。

* [Experience Hub](https://experienceleague.adobe.com/ja/docs/experience-manager-cloud-service/content/experience-hub/experience-hub) に移動し、製品のお知らせカードを使用して Adobe Brand Visibility をアクティブ化します。 **Adobe Brand Visibility を試す**&#x200B;を選択すると、[https://abv.adobe.com](https://abv.adobe.com) にリダイレクトされます。 IMS を介してログインし、ドメインとブランド名を入力してオンボーディングプロセスを開始します。
* または、[https://abv.adobe.com](https://abv.adobe.com) に直接アクセスしてログインします。

![Adobe Brand Visibility 体験版](/help/overview/assets/llm-trial.png)

#### Adobe Analytics と Adobe Customer Journey Analytics

Adobe Analytics と Adobe Customer Journey Analytics のお客様の場合は、Experience Cloud のホームページにバナーが表示されます。

![Adobe Brand Visibility 体験版を開始のバナーが表示された Experience Cloud ホームページ](/help/overview/assets/experience-cloud-llmo-trial-banner.png)

体験版は、次のいずれかの方法でアクティブ化できます。

* バナーで「**Adobe Brand Visibility 体験版を開始**」を選択します。
* [https://abv.adobe.com](https://abv.adobe.com) に直接アクセスしてログインします。

体験版がアクティブになったら、ブランド名とドメインのオンボーディングを続行します。

>[!NOTE]
>
> * **無料体験版：** AEM Cloud および Adobe Analytics／Customer Journey Analytics のお客様は、Adobe Brand Visibility の無料体験版を利用できます。
> * **2026年4月1日（PT）以降に体験版を有効化したお客様**&#x200B;は、最大 100 件のプロンプトと 1 つのドメインを使用でき、1 つのオポチュニティタイプについて最大 50 個の URL に最適化をデプロイできます。
> * **2026年4月1日（PT）より前に体験版をアクティブ化したお客様**&#x200B;は、既存の条件に従って、引き続き最大 200 個のプロンプトへのアクセス権が付与されます。
>
>含まれる制限を超えて使用するには、別途ライセンス契約が必要です。 アクセス権は「現状有姿」および「利用可能な範囲」で付与され、いつでも変更、制限、削除される場合があります。 詳しくは、アカウント担当者にお問い合わせください。

#### ブランド名とドメインのオンボーディング

Adobe Brand Visibility の使用を開始するには、ブランド名とドメインをオンボードします。

1. ブランド名と関連ドメインを入力します。

   * これは、コンテンツの分析と最適化を行うメインドメインです。

1. オンボーディングを完了します。

   * 送信すると、Adobe Brand Visibility がドメインの分析を開始し、インサイトを生成します。

>[!NOTE]
>新しく追加したプロンプトは、処理が完了するまで[ブランドの可視性ビュー](/help/dashboards/brand-visibility-overview.md)に表示されません。

>[!NOTE]
>指定したドメインは、組織内のすべてのユーザーによって使用され、変更できません。

オンボーディングフェーズ中に、カテゴリ、トピック、プロンプトの小さなセットが生成されます。 これらのプロンプトでのブランドプレゼンス分析は、サイトをオンボードした直後に使用できるようになります。

また、Edge での最適化をデプロイする機能も使用できます。 詳しくは、[Edge での最適化 - よくある質問](/help/dashboards/optimize-at-edge/overview.md#frequently-asked-questions)を参照してください。

さらに、トラフィック分析用に [CDN ログ転送](#step-4)を設定します。 Adobe Brand Visibility では、オポチュニティを特定し、AI での可視性を高める具体的なレコメンデーションを提供するために、ブランドプレゼンスデータと、エージェントトラフィックおよびリファラルトラフィックから得られるインサイトが必要です。

### AEM Cloud 以外のお客様

組織がビジネス契約を締結すると、組織が選択したドメインで Adobe Brand Visibility にオンボードされます。 オンボーディングが完了したら、[https://abv.adobe.com](https://abv.adobe.com) にログインします。

## 手順 2：カテゴリ、トピック、プロンプトをカスタマイズ {#step-2-customize-categories-topics-and-prompts}

サイトにオンボードしたら、オンボーディングフェーズ中に自動生成された小さなセットのプロンプトに基づいて、ブランドプレゼンス分析を表示できます。 今後は、ブランドのカテゴリ、トピック、プロンプトをカスタマイズできます。

### ブランド中心のエクスペリエンスのカテゴリ、トピック、プロンプト

カテゴリ、トピック、プロンプトは、次のように追加できます。

* **カテゴリ** - **ブランド管理**&#x200B;に移動し、「**カテゴリ**」をクリックします。 カテゴリはグローバルレベルで定義され、ブランド管理の下にあるすべてのブランドに適用されます。

  ![ナビゲーションにカテゴリを含むブランド管理](/help/assets/brand-centric-experience/llmo-app-shell.png)

* **トピックとプロンプト** - **プロンプト管理**&#x200B;に移動して、特定のブランド向けのプロンプトを含むトピックとプロンプトを作成します。

>[!NOTE]
>LLM に尋ねる正確なプロンプトは、LLM によって開示されていないので、公開されていません。

>[!NOTE]
>
> カテゴリ、トピック、プロンプトを設定する方法について詳しくは、[カテゴリ、トピック、プロンプトの設定のベストプラクティス](/help/overview/best-practices-topics-prompts.md)ページを参照してください。

## 手順 3：ブランドプレゼンスインサイト

ドメインをオンボードした後、オンボーディング中に自動的に生成されたプロンプトに基づいて、ブランドプレゼンスビューに初期インサイトが表示されます。 独自のカテゴリ、トピック、プロンプトをカスタマイズすると、Adobe Brand Visibility は指定したプロンプトに基づいてブランドプレゼンス分析を自動的にトリガーし、24 時間以内に結果を利用できるようになります。

**ブランドプレゼンス**&#x200B;に移動し、ブランドドロップダウンを使用して、ブランドプレゼンスを表示するブランドを選択します。 また、このエクスペリエンスでは、**すべてのブランド**&#x200B;レベルでブランドの可視性を確認することもできます。

## 手順 4：CDN ログ転送の情報を指定 {#step-4}

エージェントトラフィックとリファラルトラフィックに関するインサイトを取得するには、CDN ログ転送を登録して、Adobe Brand Visibility がアクセスログを読み取れるようにします。

### CDN ログ転送

**ブランド管理**&#x200B;から次のように CDN ログ転送情報を追加できます。**ブランド管理**&#x200B;を開き、**CDN** ラベルをクリックします。

![ブランド管理 - CDN ログ転送](/help/assets/brand-centric-experience/brands-management-cdn.png)

>[!NOTE]
>顧客管理 CDN（BYOCDN）を使用する際のログ転送について詳しくは、[BYOCDN ログ転送の概要](/help/overview/log-forwarding/log-forwarding-overview.md)を参照してください。


## 手順 5：ダッシュボードを探索し、アクションを実行

CDN ログ転送に関する情報を入力すると、左側のナビゲーションセクションから目的のダッシュボードにアクセスできます。

* [ブランドの可視性ビュー](/help/dashboards/brand-visibility-overview.md)で、可視性スコアを表示し、他のブランドと比較したパフォーマンスを追跡します。
* CDN ログ転送が設定されている場合は、[エージェントトラフィック](/help/dashboards/agentic-traffic.md)ダッシュボードと[リファラルトラフィック](/help/dashboards/referral-traffic.md)ダッシュボードを探索します。
* [オポチュニティ](/help/dashboards/opportunities-overview.md)を使用して、コンテンツと技術的な改善点を特定します。
* データを書き出してチームでコラボレーションしたり、同僚を招待して製品を使用したりできます。

最後に、Adobe Brand Visibility の機能を十分に理解するには、利用可能なすべての[ダッシュボード](/help/dashboards/dashboards-overview.md)を確認することをお勧めします。

