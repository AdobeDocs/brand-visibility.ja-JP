---
title: クイックスタート
description: ブランドとドメインのオンボーディング、体験版のアクティベート、Adobe Brand Visibility（旧LLM Optimizer）のセットアップの実行方法について説明します。
feature: Quickstart, Onboarding
autotag-review: '2026-07-15T18:07:16.514Z'
TQID: 'https://experienceleague.adobe.com/Hp5j1st4fkfiBVKTTL-eHQX6Ovmw61-2hX2g1T8Ui8Y'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
feature_v2:
  - id: a080bb92-ba2a-4e53-ba60-f5184d1a9e9a
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
source-git-commit: ecc41f157b55964e9983288085c17098b17507e4
workflow-type: tm+mt
source-wordcount: 1234
ht-degree: 52%

---


# クイックスタート

Adobe Brand Visibilityを使い始めるには、オンボーディングプロセスを完了してください。 次に、カテゴリ、トピック、プロンプトをカスタマイズし、CDN ログ転送を設定し、完全なインサイトを得るために[ダッシュボード](/help/dashboards/dashboards-overview.md)を開きます。

>[!NOTE]
>
>LLM Optimizerは、Adobe Brand Visibilityに進化しました。Adobeの最適化機能とSemrushのマーケットインテリジェンスを単一のワークフローで組み合わせたものです。 今日の顧客は、AIによる可視性のギャップがある場所から、機会の優先順位付けや最適化の展開まで、シームレスに移動してブランドの可視性を向上させることができます。


## ブランド中心のエクスペリエンス {#brand-centric-experience}

デフォルトでは、顧客はオンボーディング主導の設定により、焦点を絞ったブランドファーストのインターフェイスから始まります。 このインターフェイスでは、各組織は1つのアクティブなブランドと、選択できる追加の推奨ブランドから始まります。<!--Existing Adobe Brand Visibility customers will shift to this Brand Centric experience gradually.-->

## オンボーディングの概要

オンボーディングプロセスは、ドメインとブランド名のオンボーディングから開始します。 以下では、オンボーディングジャーニーの各部分と、できるだけ早くAdobe Brand Visibilityを使い始めるためのヒントについて詳しく説明します。

### Adobe Brand Visibilityによる公開ページへのアクセスを許可する

正確なコンテンツと技術的なレコメンデーションを提供するには、Adobe Brand Visibilityで公開ページにアクセスする必要があります。 これは、安全な内部 web クローラー（Spacecat/1.0 ユーザーエージェント）を通じて実現されます。

設定要件：

* Spacecat/1.0 ユーザーエージェントをサイトの robots.txt ファイルまたはボットトラフィック管理ルールの許可リストに追加します。
* ページがドメインレベルや CDN レベルでブロックされていないことを確認します。 ブロックされたページでは、インデックスを作成できません。つまり、これらのページに対して最適化タスクとインサイトを生成できません。

ダッシュボードでコンテンツの可視性が低いと表示される場合は、web クローラーがドメインにアクセスできることを確認してください。 制限付きアクセスは、インデックス作成が不完全になる一般的な原因です。

## 手順 1：ブランド名とドメインをオンボード {#step-1-onboard-your-domain}

Adobe Brand Visibilityを使い始めるには、まず体験版をアクティベートし、ブランド名とドメインをオンボーディングします。

### 体験版のアクティブ化

アクティブ化フローは、お使いのアドビ製品によって異なります。

#### AEM Cloud のお客様

AEM Cloud のお客様は、体験版をアクティブ化するために、次のいずれかを実行できます。

* [Experience Hub](https://experienceleague.adobe.com/ja/docs/experience-manager-cloud-service/content/experience-hub/experience-hub)に移動し、お知らせカードを使用してAdobe Brand Visibilityを有効にします。 **Adobe Brand Visibilityを試す**&#x200B;を選択すると、[https://abv.adobe.com](https://abv.adobe.com)にリダイレクトされます。 IMS を介してログインし、ドメインとブランド名を入力してオンボーディングプロセスを開始します。
* または、[https://abv.adobe.com](https://abv.adobe.com)に直接移動してログインします。

![Adobe Brand Visibility体験版](/help/overview/assets/llm-trial.png)

#### Adobe AnalyticsとAdobe Customer Journey Analytics

Adobe AnalyticsとAdobe Customer Journey Analyticsをご利用のお客様の場合は、Experience Cloud ホームページにバナーが表示されます。

![Adobe Brand Visibility体験版バナーを開始する](/help/overview/assets/experience-cloud-llmo-trial-banner.png)でExperience Cloud ホームページ

体験版は、次のいずれかの方法でアクティブ化できます。

* バナーで「**Adobe Brand Visibility体験版を開始**」を選択します。
* [https://abv.adobe.com](https://abv.adobe.com)に直接移動してログインします。

体験版がアクティブになったら、ブランド名とドメインのオンボーディングを続行します。

>[!NOTE]
>
> * **無償体験版：** AEM CloudおよびAdobe Analytics/Customer Journey Analyticsのお客様は、無償体験版のAdobe Brand Visibilityを使用できます。
> * **2026年4月1日（PT）以降に体験版をアクティブ化したお客様**&#x200B;は、最大 100 個のプロンプト、1 個のドメインを使用でき、単一のオポチュニティタイプに対して最大 10 個の URL をまたいで最適化をデプロイできます。
> * **2026年4月1日（PT）より前に体験版をアクティブ化したお客様**&#x200B;は、既存の条件に従って、引き続き最大 200 個のプロンプトへのアクセス権が付与されます。
>
>含まれる制限を超えて使用するには、別途ライセンス契約が必要です。 アクセス権は「現状有姿」および「利用可能な範囲」で付与され、いつでも変更、制限、削除される場合があります。 詳しくは、アカウント担当者にお問い合わせください。

#### ブランド名とドメインのオンボーディング

Adobe Brand Visibilityを使用するには、ブランド名とドメインをオンボーディングする必要があります。

1. ブランド名と関連ドメインを入力します。

   * これは、コンテンツの分析と最適化を行うメインドメインです。

1. オンボーディングを完了します。

   * 送信されたデータは、Adobe Brand Visibilityでドメインの分析とインサイトの生成に利用されます。

>[!NOTE]
>新しく追加されたプロンプトは、処理が完了するまで[ブランドの可視性ビュー](/help/dashboards/brand-visibility-overview.md)に表示されません。

>[!NOTE]
>指定したドメインは、組織内のすべてのユーザーによって使用され、変更できません。

オンボーディングフェーズ中に、カテゴリ、トピック、プロンプトの小さなセットが生成されます。 これらのプロンプトでのブランドプレゼンス分析は、サイトをオンボードした直後に使用できるようになります。

また、Edge での最適化をデプロイする機能も使用できます。 詳しくは、[Edgeでの最適化 – よくある質問](/help/dashboards/optimize-at-edge/overview.md#frequently-asked-questions)を参照してください。

さらに、トラフィック分析用に [CDN ログ転送](#step-4)を設定します。 Adobe Brand Visibilityなら、AI エージェントとリファラルトラフィックからブランドプレゼンスデータとインサイトを獲得し、ビジネス機会を特定して、AIによる可視性を強化するための推奨事項を処方できます。

### AEM Cloud 以外のお客様

組織が業務契約書を完成させた後、選択したドメインでAdobe Brand Visibilityにオンボーディングされます。 オンボーディングが完了したら、[https://abv.adobe.com](https://abv.adobe.com)でログインします。

## 手順 2：カテゴリ、トピック、プロンプトをカスタマイズ {#step-2-customize-categories-topics-and-prompts}

サイトにオンボードしたら、オンボーディングフェーズ中に自動生成された小さなセットのプロンプトに基づいて、ブランドプレゼンス分析を表示できます。 今後は、ブランドのカテゴリ、トピック、プロンプトをカスタマイズできます。

### ブランド中心のエクスペリエンスのカテゴリ、トピック、プロンプト

カテゴリ、トピック、プロンプトは、次のように追加できます。

* **カテゴリ** - **ブランド管理**&#x200B;に移動し、**カテゴリ**&#x200B;をクリックします。 カテゴリはグローバルレベルで定義され、ブランド管理の下にあるすべてのブランドに適用されます。

  ![ナビゲーションにカテゴリを含むブランド管理](/help/assets/brand-centric-experience/llmo-app-shell.png)

* **トピックとプロンプト** - **プロンプト管理**&#x200B;に移動して、特定のブランドのプロンプトを含むトピックとプロンプトを作成します。

>[!NOTE]
>LLM に尋ねる正確なプロンプトは、LLM によって開示されていないので、公開されていません。

>[!NOTE]
>
> カテゴリ、トピック、プロンプトを設定する方法について詳しくは、[カテゴリ、トピック、プロンプトの設定のベストプラクティス](/help/overview/best-practices-topics-prompts.md)ページを参照してください。

## 手順 3：ブランドプレゼンスインサイト

ドメインをオンボードした後、オンボーディング中に自動的に生成されたプロンプトに基づいて、ブランドプレゼンスビューに初期インサイトが表示されます。 独自のカテゴリー、トピック、プロンプトをカスタマイズすると、Adobe Brand Visibilityが入力したプロンプトに基づいてブランドプレゼンス分析を自動的にトリガーし、24時間以内に結果を表示します。

**ブランドプレゼンス**&#x200B;に移動し、ブランド ドロップダウンを使用してブランドプレゼンスを表示するブランドを選択します。 また、このエクスペリエンスでは、**すべてのブランド**&#x200B;レベルでブランドの可視性を確認することもできます。

## 手順 4：CDN ログ転送の情報を指定 {#step-4}

エージェント型トラフィックとリファラルトラフィックインサイトを活用するには、CDN ログ転送を登録して、Adobe Brand Visibilityがアクセスログを読み取れるようにします。

### CDN ログ転送

**Brands Management**&#x200B;からCDN ログ転送情報を追加できます。**Brands Management**&#x200B;を開き、**CDN** ラベルをクリックします。

![ブランド管理 - CDN ログ転送](/help/assets/brand-centric-experience/brands-management-cdn.png)

>[!NOTE]
>顧客管理 CDN（BYOCDN）を使用する際のログ転送について詳しくは、[BYOCDN ログ転送の概要](/help/overview/log-forwarding/log-forwarding-overview.md)を参照してください。


## 手順 5：ダッシュボードを探索し、アクションを実行

CDN ログ転送に関する情報を入力すると、左側のナビゲーションセクションから目的のダッシュボードにアクセスできます。

* [&#x200B; ブランド ビュー](/help/dashboards/brand-visibility-overview.md)を表示し、可視性スコアを表示し、他のブランドの可視性に対するパフォーマンスを追跡します。
* CDN ログ転送が設定されている場合は、[エージェントトラフィック](/help/dashboards/agentic-traffic.md)ダッシュボードと[リファラルトラフィック](/help/dashboards/referral-traffic.md)ダッシュボードを探索します。
* [オポチュニティ](/help/dashboards/opportunities-overview.md)を使用して、コンテンツと技術的な改善点を特定します。
* データを書き出してチームでコラボレーションしたり、同僚を招待して製品を使用したりできます。

最後に、Adobe Brand Visibilityの機能を完全に理解するには、利用可能なすべての[&#x200B; ダッシュボード &#x200B;](/help/dashboards/dashboards-overview.md)を確認する必要があります。

