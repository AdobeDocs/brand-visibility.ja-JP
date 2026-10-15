---
title: ログ転送 - Akamai
description: Adobe Brand Visibility でのエージェントトラフィックのデータ収集において、Akamai からアドビの S3 バケットに CDN ログを転送する方法について説明します。
feature: Agentic Traffic
autotag-review: '2026-07-15T17:40:31.728Z'
TQID: 'https://experienceleague.adobe.com/I-FHVzjiUvTwncGnfR2aAV2lOgtyltvac8aRN5LEQoE'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
  - id: e0828736-236a-487b-a478-5a635455eadc
    internal-label: Traffic analytics
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
  - id: e06fae5f-830b-4222-a469-b5e148d36465
    internal-label: Agentic traffic
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '624'
ht-degree: 100%
---

# ログ転送：Akamai {#log-forwarding-akamai}

このページでは、エージェントトラフィックのデータ収集を行うために、Akamai の CDN ログをアドビの S3 バケットに転送する方法について説明します。 Adobe Brand Visibility にオンボードするには、Adobe Brand Visibility CDN 設定ページを使用します。 オンボーディングプロセスが完了したら、このページに記載されている手順に従って、Akamai コントロールパネルでログ転送を設定します。

## 手順 1：Adobe Brand Visibility でのオンボーディング {#step-1}

Adobe Brand Visibility ページ [https://abv.adobe.com/](https://abv.adobe.com/) で、次の操作を行います。

1. **ブランド管理**&#x200B;に移動します。

1. **CDN** ラベルをクリックします。

   ![ブランド管理 - CDN ログ転送](/help/assets/brand-centric-experience/brands-management-cdn.png)

1. 「**開始**」をクリックします。

   <!--![Onboard CDN button](/help/overview/assets/log-forwarding/common/onboard-cdn-button.png)-->

1. 「**AI トラフィックインサイトをアクティブ化**」の横にある「**設定**」をクリックします。

   ![設定](/help/overview/assets/log-forwarding/common/configure.png)

1. 「**Akamai（BYOCDN）**」を選択します。

   ![「Akamai」を選択](/help/overview/assets/log-forwarding/akamai/akamai-select.png)

1. 「**オンボード**」をクリックします。

   <!--![Onboard button](/help/overview/assets/log-forwarding/common/onboard-button.png)-->

## 手順 2：Akamai でストリームを作成 {#step-2}

Akamai コントロールパネル（[https://control.akamai.com/](https://control.akamai.com/)）で、Akamai 公式ドキュメントの手順に従って[ストリームを作成](https://techdocs.akamai.com/datastream2/docs/create-stream)します。

## 手順 3：データパラメーターを選択 {#step-3}

ストリームを作成したら、Akamai コントロールパネルで「**次へ**」をクリックして、「**データセット**」タブに進みます。 Akamai 公式ドキュメントの手順に従って、[データパラメーター](https://techdocs.akamai.com/datastream2/docs/choose-data-parameters)を選択します。 Adobe Brand Visibility 設定の次のフィールドが必要になります。

![Adobe Brand Visibility 設定フィールド](/help/overview/assets/log-forwarding/akamai/akamai-llmo-config-fields.png)

マッピングは、次のように設定する必要があります。

* **ログ情報**
reqTimeSec -> リクエスト時間
* **地理データ**
country -> 国／地域
* **メッセージ交換データ**
reqHost -> リクエストホスト
reqPath -> リクエストパス
queryStr -> クエリ文字列（任意）
reqMethod -> リクエストメソッド
ua -> ユーザーエージェント
statusCode -> HTTP ステータスコード
rspContentType -> 応答コンテンツタイプ
* **リクエストヘッダーデータ**
referer -> リファラー
* **ネットワークパフォーマンスデータ**
timeToFirstByte -> Time to first byte

>[!NOTE]
>
>`queryStr` パラメーターはオプションです。 クエリ文字列に PII 情報が含まれている場合は、省略できます。

Akamai データセットフィールド（ID を含む）は次のとおりです。

1100, # reqTimeSec -> リクエスト時間
2012, # country -> 国／地域
1011, # reqHost -> リクエストホスト
1013, # reqPath -> リクエストパス
2009、# queryStr -> クエリ文字列（任意）
1012, # reqMethod -> リクエストメソッド
1017, # ua -> ユーザーエージェント
1008, # statusCode -> HTTP ステータスコード
1032, # referer -> リファラー
1016, # rspContentType -> 応答コンテンツタイプ
2025  # timeToFirstByte -> Time to first byte

## 手順 4：宛先を設定 {#step-4}

データストリームを作成し、パラメーターを選択したら、宛先を設定する必要があります。 宛先を設定するには、次の手順に従います。

1. **宛先**&#x200B;で、「**S3**」を選択します。
2. **名前**&#x200B;で、宛先のわかりやすい説明を入力します。
3. **バケット**&#x200B;で、Adobe Brand Visibility 設定ページから&#x200B;**バケット名**&#x200B;をコピーします。

   ![バケット名](/help/overview/assets/log-forwarding/common/bucket-name.png)

4. **フォルダーパス**&#x200B;で、Adobe Brand Visibility 設定ページから&#x200B;**パス**&#x200B;をコピーします。

   ![パス設定](/help/overview/assets/log-forwarding/akamai/akamai-path-config.png)

5. **地域**&#x200B;で、Adobe Brand Visibility 設定ページから&#x200B;**地域**&#x200B;をコピーします。

   <!--![Region](/help/overview/assets/log-forwarding/common/region.png)-->

6. **アクセスキー ID** と&#x200B;**秘密鍵アクセスキー**&#x200B;で、Adobe Brand Visibility 設定ページから両方の値をコピーします。

   ![アクセスキー](/help/overview/assets/log-forwarding/common/access-keys.png)

7. 「**検証して保存**」をクリックして、宛先への接続を検証し、指定した詳細を保存します。 この検証プロセスの一部として、システムは指定されたアクセスキー識別子と秘密鍵アクセスキーを使用して、ファイル名に `Akamai_access_verification_[TimeStamp].txt` 形式のタイムスタンプを含む検証ファイルを S3 フォルダーに作成します。 このファイルは、検証プロセスが成功し、ログの送信先となる Amazon S3 バケットとフォルダーへのアクセス権がある場合にのみ表示されます。

8. **配信オプション**&#x200B;メニューで、「**ファイル名**」フィールドを次のように編集します。

   a. **接頭辞**&#x200B;を変更します。 Adobe Brand Visibility 設定ページの&#x200B;**ログファイル接頭辞**&#x200B;から値をコピーします。

   ```
   {%Y}-{%m}-{%d}T{%H}:{%M}:{%S}.000
   ```

   b. **接尾辞**&#x200B;を変更します。 Adobe Brand Visibility 設定ページの&#x200B;**ログファイル接尾辞**&#x200B;から値をコピーします。

9. **プッシュ頻度**&#x200B;を変更します。 Adobe Brand Visibility 設定ページの&#x200B;**ログ間隔**&#x200B;から値をコピーします。

   ![ログ間隔](/help/overview/assets/log-forwarding/akamai/akamai-log-interval.png)

10. 「**次へ**」をクリックして、プロセスを完了します。

最終検証の前に、設定は次の例のようになります。

![設定の検証](/help/overview/assets/log-forwarding/akamai/akamai-validation.png)
