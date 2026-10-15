---
title: BYOCDN ログ転送の概要
description: Adobe Brand Visibility でのエージェントトラフィックのデータ収集において、プロバイダーからアドビの S3 バケットに CDN ログを転送する方法について説明します。
feature: Agentic Traffic
autotag-review: '2026-07-15T18:07:52.453Z'
TQID: 'https://experienceleague.adobe.com/iN1Tm-7j2FTQ1UodWvCZpOSy0FnQEyMkBMZIL9z3t38'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
    internal-label: Optimize at edge
  - id: e0828736-236a-487b-a478-5a635455eadc
    internal-label: Traffic analytics
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
  - id: dd952468-5202-43af-a365-6e0d2e67a703
    internal-label: BYOCDN
  - id: e06fae5f-830b-4222-a469-b5e148d36465
    internal-label: Agentic traffic
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '218'
ht-degree: 100%
---

# BYOCDN ログ転送の概要 {#cdn-log-forwarding}

顧客管理 CDN（BYOCDN）のログ転送とは、CDN アクセスログをアドビの Amazon S3 バケットに送信し、Adobe Brand Visibility がエージェントトラフィックデータを収集および分析できるようにするプロセスです。 CDN ログ転送がない場合、[エージェントトラフィック](/help/dashboards/agentic-traffic.md)ダッシュボードに指標を表示できません。

以下に示すガイドは、次の同じ 2 段階のワークフローに従います。

1. **Adobe Brand Visibility でオンボード** - [CDN 設定](/help/dashboards/customer-configuration.md)ページで CDN を登録し、必要な S3 資格情報とパスの詳細を生成します。
2. **CDN を設定** - これらの詳細を使用して、CDN プロバイダーのコンソールでログ転送ジョブを作成（またはログを手動でアップロード）します。 CloudFront の場合、コンソールを使用するか、**AWS CLI** のみを使用して配信設定を完了できます。[CloudFront（AWS CLI）](/help/overview/log-forwarding/cloudfront-cli.md)を参照してください。

## CDN プロバイダー {#cdn-providers}

CDN プロバイダーの対応するガイドに従います。

| CDN プロバイダー | ガイド |
|---|---|
| Akamai | [ガイドを表示](/help/overview/log-forwarding/akamai.md) |
| Cloudflare | [ガイドを表示](/help/overview/log-forwarding/cloudflare.md) |
| CloudFront（コンソール） | [ガイドを表示](/help/overview/log-forwarding/cloudfront.md) |
| CloudFront（AWS CLI） | [ガイドを表示](/help/overview/log-forwarding/cloudfront-cli.md) |
| Fastly | [ガイドを表示](/help/overview/log-forwarding/fastly.md) |
| Imperva | [ガイドを表示](/help/overview/log-forwarding/imperva.md) |
| その他（手動／サポートされていない CDN） | [ガイドを表示](/help/overview/log-forwarding/other.md) |

>[!NOTE]
>
>上記にリストされていない CDN プロバイダーの場合は、**その他（手動／サポートされていない CDN）**&#x200B;ガイドを使用してください。このガイドでは、手動アップロード、アドホックスクリプト、ネイティブにサポートされていない CDN について説明します。
