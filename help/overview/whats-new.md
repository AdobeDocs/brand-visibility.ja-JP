---
title: Adobe Brand Visibility の新機能
description: LLM Optimizer が Adobe Brand Visibility へと進化し、アドビの最適化機能と Semrush のマーケットインテリジェンスがどのように統合されたかについて説明します。新しく追加された機能、名称が変更された項目、変更されていない項目についても確認できます。
feature: Onboarding
jira: KT-22200
autotag-review: '2026-07-30T20:08:00.803Z'
TQID: 'https://experienceleague.adobe.com/6U9z42S6oCyMI3Jg8rgUGmpbTxgaOw10jAe7HyaC9l8'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: "Brand Visibility"
usetq: true
feature_v2:
  - id: a080bb92-ba2a-4e53-ba60-f5184d1a9e9a
    internal-label: Getting started
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 996d3f49558b5955667946722be051805039634f
workflow-type: tm+mt
source-wordcount: '459'
ht-degree: 100%
---

# Adobe Brand Visibility の新機能

LLM Optimizer が Adobe Brand Visibility へと進化し、アドビの最適化機能と Semrush のマーケットインテリジェンスを単一のワークフローでどのように組み合わせたかを説明します。 お客様は、AI における可視性のギャップを把握し、オポチュニティに優先順位を付け、ブランドの可視性を向上させる最適化をデプロイするまでの一連の作業をシームレスに行えるようになりました。

>[!VIDEO](https://video.tv.adobe.com/v/3496516/?captions=jpn&learn=on){transcript=true}

## よくある質問

LLM Optimizer から Adobe Brand Visibility への移行に関する最も一般的な質問（ログイン先から指標の変化まで）に素早く回答します。

### Adobe Brand Visibility にはどこからログインしますか？

体験版または有料アカウントをお持ちの場合は、abv.adobe.com から Adobe ID でログインします。

### アカウントなしで Adobe Brand Visibility を試す方法はありますか？

はい。play.bv.now で公開デモを試してください。ログインは必要ありません。

### Adobe Brand Visibility で変わる LLM Optimizer の指標はありますか？

名前が変更された指標が 2 つあります。

「可視性スコア」の名称が「ブランドの可視性」に変更されました 現在は、ブランドが言及される頻度のみを基準に測定されます。 以前は、引用、掲載位置、センチメントも考慮していました。 数は違って見えるかもしれませんが、AI プレゼンスの変化を反映したものではありません。言及のみに焦点を当てた、より明確な指標です

人気度インジケーターが改善され、「トピックボリューム」に名称が変更されました。 高／中／低の推定値ではなく、実際の検索需要が表示されるようになりました。

### Adobe Brand Visibility に新しい指標はありますか？

はい。 Adobe Brand Visibility は、web サイトが AI の回答のソースとして使用される頻度を反映する、ソースの可視性という指標を追跡するようになりました。

### シェアオブボイスの数字が変わりましたか？

はい、変わりました。 シェアオブボイスは、検索の需要とランキングの順位に基づいて可視性を反映します。これは、単純な言及シェアよりもトラフィックを重視した指標です。

<!--
### Do my mentions or citation counts look different?

No. Your existing Brand Mentions metric is now called Mentions, and your existing Citations metric keeps its name. Both continue to use the same methodology as before - each response is counted once if your brand is mentioned or your website is cited.
-->

### 既存のオポチュニティで何か変わることはありますか？

いいえ。 LLM Optimizer で現在利用可能なすべての機能は、Adobe Brand Visibility でも引き続き同じように機能します。同じオポチュニティ、識別、デプロイメントのプロセスにも変更はありません。

### 最適化測定にはどのくらいの時間がかかりますか？

約 2 週間かかります。 報告される結果に、季節性は影響を与えないことに注意することが重要です。 この手法は、web サイトのトラフィックやページの人気度ではなく、固定されたプロンプトのセットに対するパフォーマンスを測定します。 デプロイメントの前後に同じプロンプトが評価されます。

### 影響測定エンジンは、最適化の影響をどのように測定しますか？

特定の URL に対してコンテンツの可視性を復元など、サポートされているオポチュニティをデプロイすると、これらの URL に対してカスタム測定プロンプトが自動的に作成されます。 これらのプロンプトを利用してベースラインを設定し、一定期間にわたって同じプロンプトを再実行して、AI による応答の変化を追跡します。