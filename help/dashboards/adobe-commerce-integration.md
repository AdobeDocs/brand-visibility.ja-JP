---
title: Adobe Commerceとの連携
description: Adobe Commerce Cloudまたはオンプレミス、[!DNL Adobe Commerce as a Cloud Service]、Adobe Commerce Optimizer、またはサードパーティのカタログを[!DNL Adobe Brand Visibility]に接続する方法について説明します。
role: Admin, User
recommendations: noCatalog
source-git-commit: d30d8e3a0003dfea811590b3e56868a2b3f1a6cb
workflow-type: tm+mt
source-wordcount: '952'
ht-degree: 2%
---

# コマースカタログを[!DNL Adobe Brand Visibility]に接続します

コマースカタログを[!DNL Adobe Brand Visibility]に接続すると、カタログの機会を確認したり、承認済みの最適化を管理したりできます。 接続ステップは、カタログの管理場所によって異なります。

## 接続パスの選択

カタログソースに一致するタスクを使用します。

[!DNL Adobe Commerce]は、クラウド インフラストラクチャまたはオンプレミス カタログ、[!DNL Adobe Commerce Optimizer] カタログ、または[!DNL Adobe Commerce Optimizer]に取り込まれたサードパーティ カタログ上にあります

- [[!DNL Adobe Commerce Cloud]またはオンプレミスのデプロイメントまたは [!DNL Adobe Commerce as a Cloud Service]](#connect-your-adobe-commerce-cloud-or-on-premises-catalog)
- [[!DNL Adobe Commerce Optimizer]](#connect-your-adobe-commerce-optimizer-or-third-party-commerce-catalog)
- [サードパーティのコマースプラットフォーム](https://experienceleague.adobe.com/en/docs/commerce/abv-integration/third-party-commerce/third-party-commerce)

## 一般的な前提条件

カタログを接続する前に、次の点を確認してください。

- 組織は[!DNL Adobe Brand Visibility]用にプロビジョニングされています。
- ストアフロントのURLなど、接続するブランドとストアビューを把握しています。
- カタログとストアフロントのデータには、選択したコマースアーキテクチャからアクセスできます。
- サンドボックス環境と実稼動環境のどちらを設定しているかを把握しており、カタログと[!DNL Adobe Brand Visibility]は意図した環境を使用します。
- Commerce管理者は、アーキテクチャ固有のアクセスの詳細を提供できます。 [!DNL Adobe Commerce Optimizer]の場合は、テクニカルアカウントマネージャーと調整して、テナント接続を完了します。

## Adobe Commerce Cloudまたはオンプレミスまたは[!DNL Adobe Commerce as a Cloud Service] カタログに接続します {#connect-your-adobe-commerce-cloud-or-on-premises-catalog}

[!DNL Adobe Brand Visibility]が[!DNL Adobe Commerce] カタログにアクセスできるように、ストアビュー接続を設定します。 ストアビューのURL、環境ID、web サイトコード、ストアコード、ストアビューコードの準備が整っています。

1. [!DNL Adobe Brand Visibility]の左側のパネルで、**[!UICONTROL 設定]** > **[!UICONTROL ブランド管理]**&#x200B;に移動します。
1. 設定するブランドを見つけて、その鉛筆アイコンをクリックします。

   鉛筆の編集アイコンがハイライト表示されたブランド管理の![&#x200B; ブランドカード &#x200B;](assets/brand-management-edit-icon.png)

1. 「**[!UICONTROL 接続を管理]**」をクリックします。
1. 「**[!UICONTROL Commerce]**」タブをSelectし、**[!UICONTROL ストアビューを追加]**&#x200B;をクリックします。

   ![&#x200B; ストアビューのURL、Environment ID、Web サイトのコード、ストアコード、ストアビューのコードフィールドが必要なCommerce設定フォーム &#x200B;](assets/abv-commerce-paas-config.png)

1. 必要な&#x200B;**[!UICONTROL ストアビューURL]**&#x200B;を入力します。

   ストアビューのURLを使用します。 `https://brand.example.com/fr/`など、任意のロケールまたはパス接頭辞を含めます。

1. 必須の&#x200B;**[!UICONTROL 環境ID]**&#x200B;を入力します。これは、[!DNL Adobe Brand Visibility]が接続している[!DNL Adobe Commerce]環境を識別します。

1. 必要な&#x200B;**[!UICONTROL Web サイトコード]**、**[!UICONTROL ストアコード]**、**[!UICONTROL ストアビューコード]**&#x200B;を入力します。

   接続するweb サイト、ストア、ストアビューのコードを使用します。

1. 必要に応じて、[!DNL Adobe Commerce] インスタンスの&#x200B;**[!UICONTROL ホスト名]**&#x200B;を入力します。

1. 必要に応じて、[!DNL Adobe Commerce] インスタンスのURLである&#x200B;**[!UICONTROL Adobe Commerce エンドポイント]**&#x200B;を入力します。

1. [!DNL Adobe Commerce]個のAPIへのリクエストの認証に使用する&#x200B;**[!UICONTROL API キー]**&#x200B;を入力します。

   キーをコピーするには、**[!UICONTROL コピー]**&#x200B;をクリックします。

1. 「**[!UICONTROL 保存]**」をクリックします。

### フィールドの説明 {#commerce-connection-fields}

| フィールド | 説明 |
| --- | --- |
| [!UICONTROL &#x200B; ストアビューURL] | 必須。 ロケールまたはパスのプレフィックスを含む、ストアビューに対応するURL。 |
| [!UICONTROL 環境ID] | 必須。 接続がアクセスする[!DNL Adobe Commerce]環境の一意の識別子。 |
| [!UICONTROL Web サイト コード &#x200B;] | 必須。 [!DNL Adobe Commerce] web サイトのコード。 |
| [!UICONTROL &#x200B; ストアコード &#x200B;] | 必須。 [!DNL Adobe Commerce] ストアのコード。 |
| [!UICONTROL &#x200B; ストアビューコード &#x200B;] | 必須。 [!DNL Adobe Commerce] ストアビューのコード。 |
| [!UICONTROL &#x200B; ホスト名] | [!DNL Adobe Commerce] インスタンスのホスト名。 |
| [!UICONTROL Adobe Commerce エンドポイント &#x200B;] | [!DNL Adobe Commerce] インスタンスのURL。 |
| [!UICONTROL API キー] | [!DNL Adobe Commerce] APIへのアクセスに使用される認証キー。 |

ストアビュー設定を削除するには、そのエントリを開き、**[!UICONTROL 削除]**&#x200B;をクリックします。

### テナントと環境の準備状況を確認する

- 意図的でない限り、接続された&#x200B;**サンドボックス** プロジェクトが&#x200B;**本番** Commerce データと混在していないことを確認します。
- Experience CloudとCommerceで&#x200B;**ユーザーの役割**&#x200B;を調整して、デプロイアクションを承認するユーザーが双方で適切な権限を持つようにします。

承認済みカタログの強化は、[!DNL Adobe Commerce] カタログに直接適用されます。 Optimize at Edgeは、ストアフロントのAI エージェントにPDP最適化を提供します。

## Adobe Commerce Optimizerやサードパーティのコマースカタログと連携する

まずCommerce設定を開き、ストアビューを追加します。 次に、カタログソースに一致するタブに従います。 サードパーティのコマースでは、サードパーティのプラットフォームが引き続き信頼できる唯一の情報源であり、[!DNL Adobe Commerce Optimizer]は[!DNL Adobe Brand Visibility]が使用する仲介カタログを提供します。

## Commerce設定を開きます {#open-commerce-configuration}

[!DNL Adobe Commerce Optimizer]に次の手順を使用します。

1. [!DNL Adobe Brand Visibility]の左側のパネルで、**[!UICONTROL 設定]** > **[!UICONTROL ブランド管理]**&#x200B;に移動します。
1. 設定するブランドを見つけて、その鉛筆アイコンをクリックします。

   鉛筆の編集アイコンがハイライト表示されたブランド管理の![&#x200B; ブランドカード &#x200B;](assets/brand-management-edit-icon.png)

1. 「**[!UICONTROL 接続を管理]**」をクリックします。
1. 「**[!UICONTROL Commerce]**」タブをSelectし、**[!UICONTROL ストアビューを追加]**&#x200B;をクリックします。

   ![Commerce Configuration](assets/abv-commerce-config.png)

1. **[!UICONTROL ストアビューのURL]**&#x200B;を入力します（必須）。

   そのストアビューには、ロケールまたはパスのプレフィックス （例：`https://brand.example.com/`または`https://brand.example.com/fr/`）を含むストアフロント URLを使用します。

1. [!DNL Adobe Brand Visibility]が接続する必要がある[!DNL Adobe Commerce Optimizer]環境を識別する&#x200B;**[!UICONTROL 環境ID]** （必須）を入力します。
1. オプション：製品名または説明の最大文字数を設定するには、**[!UICONTROL 製品名の最大文字数を制限]**&#x200B;および&#x200B;**[!UICONTROL 製品説明の最大文字数を制限]**&#x200B;のいずれかを選択し、制限を入力します。

1. 「**[!UICONTROL 保存]**」をクリックして、設定を保存します。

保存したら、カタログまたは監査結果をストアビューに頼る前に、**初期同期**&#x200B;または検証ジョブが完了するのを待ちます。

ストアビュー設定を削除するには、そのエントリを開き、**[!UICONTROL 削除]**&#x200B;をクリックします。

### フィールドの説明

| フィールド | 説明 |
| --- | --- |
| [!UICONTROL &#x200B; ストアビューURL] | ストアビュー[!DNL Adobe Brand Visibility]のパブリック URLは、カタログおよび監査ワークフローのスコープ内と同様に扱う必要があります。 |
| [!UICONTROL 環境ID] | 接続がアクセスする[!DNL Adobe Commerce]環境の一意の識別子。 |
| 製品名の文字制限 | 生成される製品名の候補に対するオプションの最大文字数。 |
| 製品説明の文字制限 | 生成された製品説明の提案のオプションの最大文字数。 |

### テナントと環境の準備状況を確認する

- 意図的でない限り、接続された&#x200B;**サンドボックス** プロジェクトが&#x200B;**本番** Commerce データと混在していないことを確認します。
- Experience CloudとCommerceで&#x200B;**ユーザーの役割**&#x200B;を調整して、デプロイアクションを承認するユーザーが双方で適切な権限を持つようにします。

1. カタログが使用可能で、[!DNL Adobe Commerce Optimizer]に同期されていることを確認します。
1. ストアフロントの&#x200B;**[!UICONTROL ストアビューURL]**&#x200B;を入力し、**[!UICONTROL 保存]**&#x200B;をクリックします。
1. テクニカルアカウントマネージャーと協力して[!DNL Adobe Commerce Optimizer] カタログを[!DNL Adobe Brand Visibility] テナントに接続し、カタログとストアフロントデータが利用可能であることを確認します。

承認されたカタログのエンリッチメントは、レイヤーとして[!DNL Adobe Commerce Optimizer]に保存されます。 Optimize at Edgeは、ストアフロントのAI エージェントにPDP最適化を提供します。

## 次の手順

クラウドまたはオンプレミスの[!DNL Adobe Commerce]、[!DNL Adobe Commerce as a Cloud Service]、[!DNL Adobe Commerce Optimizer]、またはサードパーティのカタログを[!DNL Adobe Brand Visibility]に接続すると、カタログと製品ページのリストの機会のロックを解除できます。

- [カタログ強化の機会](./opportunities/enrich-product-catalog.md)
- [製品詳細ページ商談](./opportunities/enrich-product-detail-pages.md)
