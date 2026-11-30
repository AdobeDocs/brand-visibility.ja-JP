---
title: ADOBE BRAND VISIBILITY MCP
description: Adobe Brand Visibility （ABV） Model Context Protocol （MCP） Serverを使用して、Ask ABV、CX Enterprise Coworker、外部AI アシスタントからABV インサイトにアクセスする方法について説明します。
source-git-commit: 8b191237e7f5be9160457e59c2b612ed98b861f0
workflow-type: tm+mt
source-wordcount: '2226'
ht-degree: 2%
---

# ADOBE BRAND VISIBILITY MCP {#abv-mcp}

Adobe Brand Visibility（ABV） Model Context Protocol （MCP） Serverは、Adobe Brand Visibilityのインテリジェンスと機能を任意のAI アシスタントに直接取り込みます。

自然言語を使用すると、次のことが可能になります。

* AIが生成した回答で、企業がどのように見えるかを把握しましょう。
* 競争力の分析と市場機会の特定。
* AI プラットフォームが自社をどのように表現するのか、どのソースがAIによる回答の生成に影響を与えるのかを把握しましょう。
* プロンプトモニタリング戦略の構築と改善。
* AIによる可視性を向上させる機会を特定し、サポートされている最適化を実施します。
* AI ボットとAI エージェントが自社のweb サイトにどのようにアクセスし、AI プラットフォームがどのようにリファラルトラフィックを促進するのかを把握しましょう。
* ドキュメント、PDF、画像をアップロードして、質問のコンテキストを補足したり、独自の情報をAdobe Brand Visibilityのインサイトと組み合わせたりできます。

回答には、Adobe Brand Visibilityのデータが使用されます。また、必要に応じて、製品内の関連するビューへのリンクも含めることができます。これにより、調査結果を検証し、分析を継続することができます。

>[!NOTE]
>
>Adobe Brand Visibility MCPは、有料ABVのお客様のみが利用できます。

## 会話体験によるAdobe Adobe Brand Visibilityへのアクセス {#conversational-experiences}

複数の会話体験をまたいで、自然言語を利用してAdobe Brand Visibilityを利用できます。

### ABV に質問 {#ask-abv}

Abvに質問することは、Adobe Brand Visibility内のネイティブの会話体験です。

ブランドのAIに対する可視性について質問したり、パフォーマンスの傾向を調査したり、競合他社のインサイトを探ったり、個々のダッシュボードを操作することなく、ブランドのAI認知度を向上させる機会を特定したりすることができます。

Adobe Experience Manager Assetsなら、ドキュメント、PDF、画像をアップロードし、独自のビジネスコンテキストをAdobe Brand Visibilityのインテリジェンスと組み合わせることができます。

**はじめに**

1. [https://abv.adobe.com](https://abv.adobe.com)でAdobe Brand Visibilityにログインします。
1. **ABVに質問**&#x200B;を開きます。
1. ブランドのAIに対する可視性について質問しましょう。
1. 必要に応じて、ドキュメント、PDFまたは画像をアップロードして、質問のコンテキストを追加します。
1. フォローアップの質問でインサイトを獲得し、分析を改善できます。

例：

*過去4週間でブランドのシェアオブボイスはどのように変化し、どの競合他社が知名度を上げましたか？*

![&#x200B; ブランド別のシェアオブボイスとブランドの可視性を示すABVの会話を依頼](/help/dashboards/abv-mcp/assets/abv-mcp-ask-abv.png)

#### 独自のドキュメントや画像の操作 {#work-with-your-own-documents-and-images}

ファイルを直接ABVに聞く会話にアップロードして、質問のコンテキストを追加します。

例えば、次をアップロードできます。

* マーケティング戦略とキャンペーンの概要：
* ビジネスの優先事項と製品発売計画。
* ブランドガイドラインと製品情報。
* パフォーマンスレポートと競合調査：
* AIが生成した回答などの関連情報のスクリーンショット。

ABVでは、アップロードしたファイル内の情報とAdobe Brand Visibilityのデータを組み合わせて、ビジネス上の疑問を調査し、関連する機会を特定することができます。

### CX Enterprise Coworker {#cx-enterprise-coworker}

Adobe Brand Visibilityは、CX Enterprise Coworkerとネイティブに統合されているため、Adobe Adobe Brand Visibilityのインサイトやサポートされているアクションに、Workfrontのエクスペリエンスから直接アクセスできます。

また、Adobe Brand Visibilityのインテリジェンスを他のコネクテッドAdobe製品と組み合わせて使用することで、製品をまたいだワークフローをサポートすることもできます。

Adobe Brand Visibility MCP ServerはCoworker Gatewayと統合され、デフォルトのCoworker マニフェストにはCoworker Gatewayが含まれます。 組織が有効になっていて、デフォルト設定を使用している場合は、ABV MCP サーバーを手動で登録、接続または設定する必要はありません。

**はじめに**

1. CX Enterprise Coworkerを開きます。
1. 会話を始める。
1. ブランドのAIに対する可視性について質問しましょう。

例：

*Adobe Brand Visibilityを使用して、過去4週間のブランドのブランドプレゼンス実績の経営陣概要を教えてください。*

![Adobe Brand Visibilityからのブランドプレゼンスの概要を示すCX Enterprise Coworkerの会話](/help/dashboards/abv-mcp/assets/abv-mcp-cx-enterprise-coworker.png)

>[!NOTE]
>
>既存の製品使用権限とユーザー権限により、Adobe Brand Visibility機能へのアクセスが管理されます。

### 外部AI アシスタント {#external-ai-assistants}

Adobe Brand Visibility MCP Serverを介して、Adobe Brand Visibilityを互換性のある外部AI アシスタントに接続できます。

これにより、任意のAI アシスタント内でAdobe Brand Visibilityのインサイトとサポートされているアクションにアクセスし、Adobe Brand Visibilityのインテリジェンスを他の接続されたアプリケーションやデータソースと組み合わせることができます。

エンタープライズ AI アシスタントのデプロイメントでは、個々のユーザーがAdobe アカウントを使用して接続する前に、管理者がコネクタを一元的に設定する必要がある場合があります。

#### 互換性のあるAI アシスタント {#compatible-ai-assistants}

Adobe Brand Visibility MCP Serverは、次のアプリケーションに接続できます。

* 人道クロード
* OpenAI ChatGPT
* Microsoft Copilot Studio
* Microsoft 365 コパイロット
* GitHub Copilot
* クロード・コード
* カーソル
* OpenAI Codex
* Gemini CLI

OAuth認証を備えたStreamable HTTP経由のリモート MCP サーバーをサポートするその他のAI アシスタントも互換性がある場合があります。

外部AI アシスタントには、初期接続と認証の設定が必要です。 サポートされる機能は、AI アシスタント、サブスクリプションプラン、管理者設定によって異なる場合があります。

## 会話体験の選択 {#choosing-a-conversational-experience}

| | ABV に質問 | CX Enterprise Coworker | 外部AI アシスタント |
|---|---|---|---|
| **アクセス先** | Adobe Brand Visibility内 | CX Enterprise Coworker内 | 任意のAI アシスタント内で設定でき |
| **プライマリ特典** | ABVにおける会話分析 | Adobeのクロスプロダクトワークフロー | 既存ワークフロー内のABV インテリジェンス |
| **必須の設定** | なし | デフォルト設定を使用する有効な組織には何も表示されません | 最初のMCP接続と認証 |
| **アクセス権限** | 既存のABV権限 | 既存のABV権限 | 既存のABV権限とクライアント固有の制御 |

## AI アシスタントを接続すると {#connect-your-ai-assistant}

この節では、外部AI アシスタントをAdobe Brand Visibility MCP Serverに接続する方法について説明します。

デフォルト設定でAsk ABVまたはCX Enterprise Coworkerを使用する場合は、次の接続手順に従う必要はありません。

### 事前準備 {#before-you-begin}

Adobe Brand Visibility MCP Serverを使用するには、次のものが必要です。

* Adobe アカウントからAdobe Brand Visibility （[https://abv.adobe.com](https://abv.adobe.com)）にアクセスします。
* 互換性のあるAI アシスタントへのアクセス：
* 必要に応じて、カスタムコネクタを設定する権限。

MCP サーバーは、Adobe Brand Visibility内でのアクセスが既に許可されている組織およびブランドにのみアクセスを提供します。

ビジネスおよびエンタープライズワークスペースでは、管理者は一度だけ組織にコネクタを追加する必要があります。 各ユーザーは、自分のAdobe アカウントを使用して接続します。

**接続の詳細**

| 設定 | 詳細 |
|---|---|
| サーバーURL | `https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility` |
| 接続名 | Adobe Brand Visibility |
| 接続タイプ | リモート MCP サーバー |
| トランスポート | ストリーマブル HTTP |
| 認証 | OAuth 2.0 |
| ログイン | 既存のAdobe アカウント |

Adobeはサーバーをホストし、パブリックインターネット経由でアクセスできるようにします。 ファイアウォール、VPNまたはIP許可リストを設定する必要はありません。

サーバーは、自動OAuth クライアント登録をサポートしています。 ほとんどのAI アシスタントでは、クライアント ID、クライアントシークレット、またはAPI キーを設定する必要はありません。

Microsoft 365 Copilot フェデレーションコネクタなどの特定のクライアントでは、追加のOAuth設定が必要です。

>[!NOTE]
>
>以下の接続手順は、2026年10月時点の各プロバイダーのドキュメントを反映しています。 メニュー名、サブスクリプション要件、サポートされている機能が変更される場合があります。

### 人道クロード {#anthropic-claude}

サポートされているプラン：無料、Pro、Max、Team、Enterprise。 無料プランは、1つのカスタムコネクタのみに制限されています。

コネクタを設定したら、[claude.ai](http://claude.ai)、Claude Desktop、Cowork、Claude モバイルアプリケーションで使用できます。 モバイルから新しいコネクタを追加することはできません。

#### 個人向けプラン：無料、プロ、マックス {#claude-individual-plans}

1. **カスタマイズ** > **コネクタ**&#x200B;に移動します。
1. 「**+ Add**」を選択し、「**カスタムコネクタを追加**」を選択します。
1. コネクタ名として`Adobe Brand Visibility`を入力します。
1. Adobe Brand Visibility MCP Server URLを入力し、**続行**&#x200B;を選択します。
1. 自動検出された認証設定を確認します。
1. 「**続行**」、「**追加**」の順に選択します。
1. Adobe Brand Visibilityの横にある&#x200B;**Connect**&#x200B;を選択します。
1. Adobe アカウントを使用してログインします。

#### グループ版およびエンタープライズ版 {#claude-team-and-enterprise-plans}

許可された組織の所有者または管理者は、最初にコネクタを追加する必要があります。

**管理者設定**

1. **組織の設定** > **コネクタ**&#x200B;に移動します。
1. **Add** > **Custom** > **Web**&#x200B;を選択します。
1. コネクタ名として`Adobe Brand Visibility`を入力します。
1. Adobe Brand Visibility MCP Server URLを入力します。
1. 検出された認証設定を確認します。
1. **認証**&#x200B;で、**必要に応じてサインイン** （推奨）または&#x200B;**今すぐサインイン**&#x200B;を選択します。
1. **リクエストヘッダー**&#x200B;を空のままにします。
1. 「**追加**」を選択します。

**個別ユーザー設定**

1. **カスタマイズ** > **コネクタ**&#x200B;に移動します。
1. Adobe Brand Visibilityを探します。
1. 「**接続**」を選択します。
1. Adobe アカウントを使用してログインします。

**会話でABVを使用**

チャット入力で「**+**」ボタンを選択し、**コネクタ**&#x200B;を開いてAdobe Brand Visibilityを有効にします。

### OpenAI ChatGPT {#openai-chatgpt}

サポートされているプラン：Plus、Pro、Business、Enterprise、Edu （2026年10月のセットアップガイドによる）

サポートされているサーフェス：Web上のChatGPT。

サポートされるアクションは、サブスクリプションプランによって異なります。 個人向けプランでは、読み取りと取得の操作のみをサポートし、Business、Enterprise、Eduでは、管理者の設定に依存する追加のアクションをサポートします。

#### 個人向けプラン - PlusおよびPro {#chatgpt-personal-plans}

1. **設定** > **アプリ** > **詳細設定**&#x200B;に移動します。
1. **開発者モード**&#x200B;を有効にします。
1. **設定** > **アプリ**&#x200B;に戻り、**作成**&#x200B;を選択します。
1. 次の設定を入力します。
   * 名前：`Adobe Brand Visibility`
   * 説明：`Answers questions about brand visibility in AI-generated answers using Adobe Brand Visibility data.`
   * MCP サーバーURL: `https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility`
   * 認証：**OAuth**
1. 接続を信頼することを確認します。
1. 「**作成**」を選択します。
1. Adobe アカウントを使用してログインします。

#### ビジネスワークスペース {#chatgpt-business-workspaces}

承認されたワークスペース管理者または所有者は、接続を作成して公開する必要があります。

1. **Workspace settings** > **Apps** > **Create**&#x200B;に移動します。
1. プロンプトが表示されたら、**開発者モード**&#x200B;を有効にします。
1. コネクタ名、説明、サーバーURL、OAuth認証を入力します。
1. **スキャンツール**&#x200B;を選択します。
1. Adobe アカウントを使用して認証します。
1. 「**作成**」を選択します。
1. 新しい会話でドラフト接続をテストします。
1. **Workspace settings** > **Apps** > **Drafts**&#x200B;に移動し、**Publish**&#x200B;を選択します。

Workspace メンバーは、アプリ設定でAdobe Brand Visibilityを見つけ、個々のAdobe アカウントを使用して接続できます。

#### エンタープライズおよび教育機関向けワークスペース {#chatgpt-enterprise-and-edu-workspaces}

1. 管理者は、**Workspace settings**/**権限と役割**/**Connected Data**&#x200B;の下で&#x200B;**開発者モード**&#x200B;を有効にします。
1. 許可されたユーザーは、個人設定で&#x200B;**開発者モード**&#x200B;を有効にします。
1. Business ワークスペースと同じ設定を使用して接続を作成します。
1. 管理者が&#x200B;**Workspace settings** > **Apps** > **Drafts**&#x200B;から接続を公開します。
1. 必要に応じて、許可されたアクションとユーザーアクセスを設定します。

>[!NOTE]
>
>新しいAdobe Brand Visibility MCP機能が利用可能になると、**管理者**&#x200B;は、**Workspace settings** > **Apps** > **Action control** > **Refresh**&#x200B;の下で、公開された接続を更新する必要がある場合があります。 新しく発見されたアクションは、明示的な有効化が必要な場合があります。

**会話でのAdobe Brand Visibilityの使用**

新しいコミュニケーションを開始し、ツールメニューから「Adobe Brand Visibility」を選択するか、メッセージ内でAdobe Brand Visibilityについて直接言及します。

追加のABV データを必要とするフォローアップの質問の場合は、必要に応じてコネクタを再度選択するかメンションします。

### Microsoft Copilot Studio {#microsoft-copilot-studio}

Microsoft Copilot Studioでは、Adobe Brand Visibility データとサポートされているアクションを使用するカスタムエージェントを構築できます。 これらのエージェントは、Microsoft TeamsやMicrosoft 365 Copilotなどのチャネルに公開できます。

**前提条件**

* Microsoft Copilot Studioにアクセスします。
* エージェントを編集する権限。
* 接続を許可するPower Platform データポリシー。

**セットアップ**

1. エージェントを開き、**ツール**&#x200B;に移動します。
1. **ツールを追加** > **新しいツール** > **モデル コンテキスト プロトコル**&#x200B;を選択します。
1. 以下を入力します。
   * サーバー名：`Adobe Brand Visibility`
   * サーバーの説明：`Provides insights into brand visibility in AI-generated answers, including mentions, citations, sentiment, share of voice, competitors, topics, agentic traffic, referral traffic, and tracked prompts.`
   * サーバーURL: `https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility`
1. 認証方法として&#x200B;**OAuth 2.0**&#x200B;を選択します。
1. **動的な検出**&#x200B;を選択します。
1. 「**作成**」、「**次**」の順に選択します。
1. **新しい接続を作成**&#x200B;を選択します。
1. Adobe アカウントを使用してログインします。
1. 「**エージェントに追加**」を選択します。
1. エージェントをテストし、選択したチャネルに公開します。

管理者は、読み取り専用エージェントが必要な場合にデータを変更する機能を無効にできます。

### Microsoft 365 コパイロット {#microsoft-365-copilot}

Microsoft 365管理者は、カスタムのフェデレーションコネクタを通じてAdobe Brand Visibilityを使用できるようにします。 フェデレーションコネクタは、読み取り専用アクセス用に設計されています。 書き込みアクションが必要な場合は、代わりにMicrosoft Copilot Studioを検討してください。

**前提条件**

* グローバル管理者またはAI管理者の権限。
* Microsoft 365 Copilot ライセンス。
* Teams開発者ポータルへのアクセス。
* AdobeのOAuth設定の詳細。

>[!NOTE]
>
>この接続を設定する前に、Adobe カスタマーサクセスエンジニアにお問い合わせください。

**セットアップ**

1. Teams Developer Portalを開きます。
1. **ツール** > **OAuth Client Registration** > **新規OAuth接続**&#x200B;に移動します。
1. Adobeが提供するOAuth設定を入力します。
1. 設定を保存し、OAuth クライアント登録IDをコピーします。
1. Microsoft 365管理センターで、**Copilot** > **Connectors** > **Gallery**&#x200B;に移動します。
1. 「**新しいコネクタを作成**」を選択します。
1. 「**MCP サーバーに接続**」を選択します。
1. 表示名として`Adobe Brand Visibility`、ベース URLとしてABV MCP Server URLを入力します。
1. OAuth登録IDを入力して保存します。
1. **ステージング済みロールアウト**&#x200B;を使用して、すべてのユーザーに展開する前に接続をテストします。

### Visual Studio CodeのGitHub コパイロット {#github-copilot-vscode}

**前提条件：** GitHub Copilotが認証されたVisual Studio Codeの最新バージョン。

1. コマンドパレットを開きます。
1. **MCP: サーバー**&#x200B;を追加します。
1. **HTTP**&#x200B;を選択します。
1. ABV MCP サーバーURLを入力します。
1. サーバー名として`adobe-brand-visibility`を入力します。
1. **Global**&#x200B;または&#x200B;**Workspace**&#x200B;設定を選択します。
1. メッセージが表示されたら、サーバーを信頼して起動します。
1. Adobe アカウントを使用してログインします。
1. Copilot Chatをエージェントモードで開き、Adobe Brand Visibilityがツールリストに表示されていることを確認します。

または、ワークスペースの`.vscode/mcp.json` ファイルに次の設定を追加します。

```json
{
  "servers": {
    "adobe-brand-visibility": {
      "type": "http",
      "url": "https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility"
    }
  }
}
```

### GitHub Copilot アプリ {#github-copilot-app}

1. **カスタマイズ** > **MCP** > **カスタムサーバーを追加**&#x200B;に移動します。
1. **HTTPS**&#x200B;を選択します。
1. タイトルとして`Adobe Brand Visibility`を入力します。
1. Adobe Brand Visibility MCP Server URLを入力します。
1. 「**保存**」を選択します。
1. プロンプトが表示されたら、Adobe アカウントを使用してログインします。

会話でコネクタを使用するには、`/`と入力し、**Adobe Brand Visibility**&#x200B;を選択します。

### クロード・コード {#claude-code}

ターミナルで次のコマンドを実行します。

```
claude mcp add --transport http adobe-brand-visibility https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility
```

`--scope user`を追加して、すべてのプロジェクトで接続を利用できるようにします。

Claude Codeを開始し、`/mcp`と入力して`adobe-brand-visibility`を選択し、**Authenticate**&#x200B;を選択して、Adobe アカウントを使用してログインします。

### カーソル {#cursor}

**カーソル設定** > **MCP** > **新しいMCP サーバーを追加**&#x200B;に移動します。

または、すべてのプロジェクトの`~/.cursor/mcp.json`または特定のプロジェクトの`.cursor/mcp.json`に次の設定を追加します。

```json
{
  "mcpServers": {
    "adobe-brand-visibility": {
      "url": "https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility"
    }
  }
}
```

サーバーの横にある&#x200B;**Connect**&#x200B;または&#x200B;**Needs login**&#x200B;を選択し、Adobe アカウントを使用して認証します。

### OpenAI Codex {#openai-codex}

次のコマンドを実行します。

```
codex mcp add adobe-brand-visibility --url https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility
codex mcp login adobe-brand-visibility
```

または、Codex デスクトップアプリケーションで、**Settings** > **MCP servers** > **Add server**&#x200B;に移動し、**Streamable HTTP**&#x200B;を選択して、ABV MCP Server URLを入力します。

### Gemini CLI {#gemini-cli}

次のコマンドを実行します。

```
gemini mcp add --transport http --scope user adobe-brand-visibility https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility
```

Gemini CLIを起動し、以下を実行します。

```
/mcp auth adobe-brand-visibility
```

Adobe アカウントを使用して認証し、`/mcp`を使用して接続を確認します。

または、`~/.gemini/settings.json`でサーバーを設定します。

```json
{
  "mcpServers": {
    "adobe-brand-visibility": {
      "httpUrl": "https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility"
    }
  }
}
```

### 他のMCP対応AI アシスタント {#other-mcp-compatible-ai-assistants}

接続する手順は、次のとおりです。

1. カスタムコネクタ MCP サーバーまたはツールを追加するオプションを探します。
1. Adobe Brand Visibility MCP Server URLを入力します。
1. OAuth認証を選択するか、自動検出された設定を使用します。
1. Adobe アカウントを使用してログインします。

ローカルにインストールされたMCP サーバーのみをサポートするAI アシスタントは、Adobe Brand Visibility MCP Serverに直接接続できません。

### 接続を確認 {#verify-your-connection}

Adobe Brand VisibilityをAI アシスタントに接続した後、コネクタを有効にして会話を開始し、次の質問を行います。

*Adobe Brand Visibilityを使用している場合、どの組織やブランドにアクセスできますか？*

アシスタントは、アクセスが許可された組織とブランドを返す必要があります。
