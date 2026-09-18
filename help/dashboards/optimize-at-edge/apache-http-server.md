<?xml version="1.0" encoding="UTF-8"?>
<xliff xmlns="urn:oasis:names:tc:xliff:document:1.2" xmlns:okp="okapi-framework:xliff-extensions" xmlns:its="http://www.w3.org/2005/11/its" xmlns:itsxlf="http://www.w3.org/ns/its-xliff/" version="1.2" its:version="2.0">
<file original="help/dashboards/optimize-at-edge/apache-http-server.md.mdsc" source-language="en-US" target-language="en-XX" datatype="x-text/markdown">
<body>
<trans-unit id="tu15" xml:space="preserve">
<source xml:lang="en-US">https://github.com/adobe/llmo-code-samples/tree/main/optimize-at-edge/apache</source>
<target xml:lang="en-XX">https://github.com/adobe/llmo-code-samples/tree/main/optimize-at-edge/apache</target>
</trans-unit>
<trans-unit id="tu1" restype="x-YAML_METADATA_HEADER_VALUE" xml:space="preserve">
<source xml:lang="en-US">Optimize at Edge - Apache HTTP Server</source>
<target xml:lang="en-XX">Edge での最適化 - Apache HTTP サーバー</target>
</trans-unit>
<trans-unit id="tu2" restype="x-YAML_METADATA_HEADER_VALUE" xml:space="preserve">
<source xml:lang="en-US">Learn how to configure Apache HTTP Server (self-hosted reverse proxy) BYOCDN for Optimize at Edge in Adobe Brand Visibility.</source>
<target xml:lang="en-XX">Adobe Brand Visibility の Edge での最適化で、Apache HTTP サーバー（セルフホスト型リバースプロキシ）を BYOCDN として設定する方法について説明します。</target>
</trans-unit>
<trans-unit id="tu3" xml:space="preserve">
<source xml:lang="en-US">Apache HTTP Server</source>
<target xml:lang="en-XX">Apache HTTP サーバー</target>
</trans-unit>
<trans-unit id="tu4" xml:space="preserve">
<source xml:lang="en-US">This configuration applies when Apache HTTP Server acts as the reverse proxy in front of your origin (a self-hosted setup, <ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>without<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph> AEM Dispatcher). It routes agentic traffic (requests from AI bots and LLM user agents) to the Edge Optimize backend service (<ph id="3" ctype="x-CODE">`live.edgeoptimize.net`</ph>). Human visitors and SEO bots continue to be served from your origin as usual. To test the configuration, after the setup is complete, look for the header <ph id="4" ctype="x-CODE">`x-edgeoptimize-request-id`</ph> in the response.</source>
<target xml:lang="en-XX">この設定は、Apache HTTP サーバーがオリジンの前段でリバースプロキシとして機能する場合（AEM Dispatcher を<ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>使用しない<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph>セルフホスト型の構成）に適用されます。 エージェントトラフィック（AI ボットや LLM ユーザーエージェントからのリクエスト）を Edge での最適化バックエンドサービス（<ph id="3" ctype="x-CODE">`live.edgeoptimize.net`</ph>）にルーティングします。 人間の訪問者と SEO ボットは、通常どおりオリジンから引き続き提供されます。 設定をテストするには、設定が完了したら、応答のヘッダー <ph id="4" ctype="x-CODE">`x-edgeoptimize-request-id`</ph> を探します。</target>
</trans-unit>
<trans-unit id="tu5" xml:space="preserve">
<source xml:lang="en-US">The integration is a set of native Apache <ph id="1" ctype="x-CODE">`Include`</ph> files — there is no code or worker to deploy. You download three files, set your API key, and add two <ph id="2" ctype="x-CODE">`Include`</ph> lines to your virtual host.</source>
<target xml:lang="en-XX">この統合は、Apache のネイティブな <ph id="1" ctype="x-CODE">`Include`</ph> ファイルのセットであり、デプロイするコードやワーカーはありません。 3 つのファイルをダウンロードし、API キーを設定して、仮想ホストに 2 <ph id="2" ctype="x-CODE">`Include`</ph> 行を追加します。</target>
</trans-unit>
<trans-unit id="tu6" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>Prerequisites<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>前提条件<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu7" xml:space="preserve">
<source xml:lang="en-US">Before you set up the Apache routing rules, ensure you have:</source>
<target xml:lang="en-XX">Apache のルーティングルールを設定する前に、次のものがあることを確認します。</target>
</trans-unit>
<trans-unit id="tu8" xml:space="preserve">
<source xml:lang="en-US">Apache HTTP Server 2.4 or later with these modules enabled: <ph id="1" ctype="x-CODE">`proxy`</ph>, <ph id="2" ctype="x-CODE">`proxy_http`</ph>, <ph id="3" ctype="x-CODE">`ssl`</ph>, <ph id="4" ctype="x-CODE">`rewrite`</ph>, <ph id="5" ctype="x-CODE">`headers`</ph>, <ph id="6" ctype="x-CODE">`env`</ph>, and <ph id="7" ctype="x-CODE">`setenvif`</ph>.</source>
<target xml:lang="en-XX">これらのモジュールが有効になっている Apache HTTP サーバー 2.4 以降：<ph id="1" ctype="x-CODE">`proxy`</ph>、<ph id="2" ctype="x-CODE">`proxy_http`</ph>、<ph id="3" ctype="x-CODE">`ssl`</ph>、<ph id="4" ctype="x-CODE">`rewrite`</ph>、<ph id="5" ctype="x-CODE">`headers`</ph>、<ph id="6" ctype="x-CODE">`env`</ph>、<ph id="7" ctype="x-CODE">`setenvif`</ph>。</target>
</trans-unit>
<trans-unit id="tu9" xml:space="preserve">
<source xml:lang="en-US">Access to your Apache configuration (the <ph id="1" ctype="x-CODE">`&lt;VirtualHost>`</ph> for your site) and the ability to reload Apache.</source>
<target xml:lang="en-XX">Apache 設定（サイトの <ph id="1" ctype="x-CODE">`&lt;VirtualHost>`</ph>）へのアクセス権と、Apache を再読み込みできる権限。</target>
</trans-unit>
<trans-unit id="tu10" xml:space="preserve">
<source xml:lang="en-US">An Edge Optimize API key retrieved from the Adobe Brand Visibility UI. For steps, see <ph id="1" ctype="x-LINK">[</ph>Retrieve your API keys<ph id="2" ctype="x-LINK">](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#production-api-key)</ph>.</source>
<target xml:lang="en-XX">Adobe Brand Visibility UI から取得された Edge Optimize API キー。 手順について詳しくは、<ph id="1" ctype="x-LINK">[</ph>API キーの取得<ph id="2" ctype="x-LINK">](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#production-api-key)</ph>を参照してください。</target>
</trans-unit>
<trans-unit id="tu11" xml:space="preserve">
<source xml:lang="en-US">(Optional) To test staging routing, see <ph id="1" ctype="x-LINK">[</ph>Staging API key<ph id="2" ctype="x-LINK">](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#staging-api-key-optional)</ph>.</source>
<target xml:lang="en-XX">（オプション）ステージングルーティングをテストするには、<ph id="1" ctype="x-LINK">[</ph>Staging API キー<ph id="2" ctype="x-LINK">](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#staging-api-key-optional)</ph>を参照してください。</target>
</trans-unit>
<trans-unit id="tu12" xml:space="preserve">
<source xml:lang="en-US">Configuration</source>
<target xml:lang="en-XX">設定</target>
</trans-unit>
<trans-unit id="tu13" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>1. Download the configuration files<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>1. 設定ファイルをダウンロード<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu14" xml:space="preserve">
<source xml:lang="en-US">Download the three Edge Optimize include files from the <ph id="1" ctype="x-LINK">&lbrack;</ph>Optimize at Edge code samples repository<ph id="2" ctype="x-LINK">[#$tu15]</ph> and place them in a directory on your Apache server (for example, <ph id="3" ctype="x-CODE">`conf/oae/`</ph>):</source>
<target xml:lang="en-XX"><ph id="1" ctype="x-LINK">&lbrack;</ph>Edge での最適化コードサンプルリポジトリ<ph id="2" ctype="x-LINK">[#$tu15]</ph>から 3 つの Edge での最適化インクルードファイルをダウンロードし、Apache サーバー上のディレクトリ（例：<ph id="3" ctype="x-CODE">`conf/oae/`</ph>）に配置します。</target>
</trans-unit>
<trans-unit id="tu16" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">File</source>
<target xml:lang="en-XX">ファイル</target>
</trans-unit>
<trans-unit id="tu17" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Purpose</source>
<target xml:lang="en-XX">目的</target>
</trans-unit>
<trans-unit id="tu18" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`oae-routing.conf`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`oae-routing.conf`</ph></target>
</trans-unit>
<trans-unit id="tu19" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Detects AI bots, injects the Edge Optimize headers, routes HTML page requests to the backend, and sets up cache isolation and failover.</source>
<target xml:lang="en-XX">AI ボットを検出し、Edge での最適化ヘッダーを挿入して、HTML ページのリクエストをバックエンドにルーティングし、キャッシュの分離とフェイルオーバーを設定します。</target>
</trans-unit>
<trans-unit id="tu20" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`oae-failover.conf`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`oae-failover.conf`</ph></target>
</trans-unit>
<trans-unit id="tu21" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Replays the original request against your origin if Edge Optimize returns an error.</source>
<target xml:lang="en-XX">Edge での最適化がエラーを返した場合に、元のリクエストをオリジンに対して再実行します。</target>
</trans-unit>
<trans-unit id="tu22" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`domains.conf`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`domains.conf`</ph></target>
</trans-unit>
<trans-unit id="tu23" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Enables Optimize at Edge per domain and holds your API key.</source>
<target xml:lang="en-XX">ドメインごとに Edge での最適化を有効にし、API キーを保持します。</target>
</trans-unit>
<trans-unit id="tu24" xml:space="preserve">
<source xml:lang="en-US">You do not need to modify <ph id="1" ctype="x-CODE">`oae-routing.conf`</ph> or <ph id="2" ctype="x-CODE">`oae-failover.conf`</ph> — use them as-is.</source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`oae-routing.conf`</ph> と <ph id="2" ctype="x-CODE">`oae-failover.conf`</ph> を変更する必要はありません。そのまま使用します。</target>
</trans-unit>
<trans-unit id="tu25" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>2. Enable your domain and set the API key (<ph id="2" ctype="x-CODE">`domains.conf`</ph>)<ph id="3" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>2. ドメインを有効にして API キー（<ph id="2" ctype="x-CODE">`domains.conf`</ph>）を設定<ph id="3" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu26" xml:space="preserve">
<source xml:lang="en-US">Edit <ph id="1" ctype="x-CODE">`domains.conf`</ph> and add one line per domain you are enabling. Replace the host with your domain and <ph id="2" ctype="x-CODE">`YOUR_API_KEY`</ph> with the key from the Adobe Brand Visibility UI. Domains not listed route to origin unchanged, so you can enable one domain at a time.</source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`domains.conf`</ph> を編集し、有効にするドメインごとに 1 行を追加します。 ホストを自分のドメインに置き換え、<ph id="2" ctype="x-CODE">`YOUR_API_KEY`</ph> を Adobe Brand Visibility UI から取得したキーに置き換えます。 リストに含まれていないドメインは変更されずにオリジンにルーティングされるので、一度に 1 つのドメインを有効にできます。</target>
</trans-unit>
<trans-unit id="tu27" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>3. Include the files in your virtual host<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>3. 仮想ホストにファイルを組み込む<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu28" xml:space="preserve">
<source xml:lang="en-US">Add the two <ph id="1" ctype="x-CODE">`Include`</ph> lines to your existing <ph id="2" ctype="x-CODE">`&lt;VirtualHost *:443>`</ph>. The routing file goes <ph id="3" ctype="x-STRONG_EMPHASIS">**</ph>before<ph id="4" ctype="x-STRONG_EMPHASIS">**</ph> your rewrite and <ph id="5" ctype="x-CODE">`ProxyPass`</ph> rules; the failover file goes <ph id="6" ctype="x-STRONG_EMPHASIS">**</ph>after<ph id="7" ctype="x-STRONG_EMPHASIS">**</ph> them. In the example below, lines marked <ph id="8" ctype="x-CODE">`#NEWLINE`</ph> are the only lines you add for Optimize at Edge — everything else (<ph id="9" ctype="x-CODE">`ServerName`</ph>, <ph id="10" ctype="x-CODE">`ProxyPass`</ph>, and the rest) is your existing, unchanged configuration.</source>
<target xml:lang="en-XX">既存の <ph id="2" ctype="x-CODE">`&lt;VirtualHost *:443>`</ph> に 2 行の <ph id="1" ctype="x-CODE">`Include`</ph> を追加します。 ルーティングファイルは、既存の書き換えおよび <ph id="5" ctype="x-CODE">`ProxyPass`</ph> ルールよりも<ph id="3" ctype="x-STRONG_EMPHASIS">**</ph>前<ph id="4" ctype="x-STRONG_EMPHASIS">**</ph>に配置し、フェイルオーバーファイルはそれらの<ph id="6" ctype="x-STRONG_EMPHASIS">**</ph>後<ph id="7" ctype="x-STRONG_EMPHASIS">**</ph>に配置します。 以下の例では、<ph id="8" ctype="x-CODE">`#NEWLINE`</ph> のマークが付いた行だけが Edge での最適化に追加する行です。それ以外（<ph id="9" ctype="x-CODE">`ServerName`</ph>、<ph id="10" ctype="x-CODE">`ProxyPass`</ph>、その他）はすべて既存の変更されていない設定です。</target>
</trans-unit>
<trans-unit id="tu29" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>4. Reload Apache<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>4. Apache をリロード<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu30" xml:space="preserve">
<source xml:lang="en-US">Validate the configuration and reload Apache to apply the changes.</source>
<target xml:lang="en-XX">設定を検証し、Apache をリロードして、変更を適用します。</target>
</trans-unit>
<trans-unit id="tu31" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-regxph" equiv-text="&lbrack;!NOTE">[!NOTE]</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-regxph" equiv-text="&lbrack;!NOTE">[!NOTE]</ph></target>
</trans-unit>
<trans-unit id="tu32" xml:space="preserve">
<source xml:lang="en-US">Bot-optimized and human responses are kept in separate cache entries automatically (the routing file sets <ph id="1" ctype="x-CODE">`Vary: x-edgeoptimize-config`</ph>). If your Apache already uses <ph id="2" ctype="x-CODE">`mod_cache`</ph>, ensure it has <ph id="3" ctype="x-CODE">`CacheQuickHandler Off`</ph> so the cache lookup runs after the Edge Optimize headers are set.</source>
<target xml:lang="en-XX">ボット向けに最適化された応答と人間向けの応答は、自動的に別々のキャッシュエントリとして保持されます（ルーティングファイルによって <ph id="1" ctype="x-CODE">`Vary: x-edgeoptimize-config`</ph> が設定されます）。 Apache ですでに <ph id="2" ctype="x-CODE">`mod_cache`</ph> を使用している場合は、Edge での最適化ヘッダーの設定後にキャッシュ検索が実行されるよう、<ph id="3" ctype="x-CODE">`CacheQuickHandler Off`</ph> が設定されていることを確認します。</target>
</trans-unit>
<trans-unit id="tu33" xml:space="preserve">
<source xml:lang="en-US">Allow Optimize at Edge through firewall rules (optional)</source>
<target xml:lang="en-XX">ファイアウォールルールで Edge での最適化を許可（任意）</target>
</trans-unit>
<trans-unit id="tu34" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-SNIPPET">{{waf-allowlist-setup}}</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-SNIPPET">{{waf-allowlist-setup}}</ph></target>
</trans-unit>
<trans-unit id="tu35" xml:space="preserve">
<source xml:lang="en-US">Verify the setup</source>
<target xml:lang="en-XX">設定の検証</target>
</trans-unit>
<trans-unit id="tu36" xml:space="preserve">
<source xml:lang="en-US">After completing the setup, verify that bot traffic is being routed to Edge Optimize and that human traffic remains unaffected.</source>
<target xml:lang="en-XX">設定が完了したら、ボットトラフィックが Edge での最適化にルーティングされていることと、人間のトラフィックに影響がないことを確認します。</target>
</trans-unit>
<trans-unit id="tu37" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>1. Test bot traffic (should be optimized)<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>1. ボットトラフィックをテスト（最適化する必要があります）<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu38" xml:space="preserve">
<source xml:lang="en-US">Simulate an AI bot request using an agentic user-agent:</source>
<target xml:lang="en-XX">エージェント型ユーザーエージェントを使用して、AI ボットリクエストをシミュレートします。</target>
</trans-unit>
<trans-unit id="tu39" xml:space="preserve">
<source xml:lang="en-US">A successful response includes the <ph id="1" ctype="x-CODE">`x-edgeoptimize-request-id`</ph> header, confirming that the request was routed through Edge Optimize:</source>
<target xml:lang="en-XX">正常な応答には、リクエストが Edge での最適化を経由してルーティングされたことを確認する <ph id="1" ctype="x-CODE">`x-edgeoptimize-request-id`</ph> ヘッダーが含まれます。</target>
</trans-unit>
<trans-unit id="tu40" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>2. Test human traffic (should NOT be affected)<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>2. 人間のトラフィックをテスト（影響を受けません）<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu41" xml:space="preserve">
<source xml:lang="en-US">Simulate a regular human browser request:</source>
<target xml:lang="en-XX">通常の人間によるブラウザーリクエストをシミュレートします。</target>
</trans-unit>
<trans-unit id="tu42" xml:space="preserve">
<source xml:lang="en-US">The response should <ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>not<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph> contain the <ph id="3" ctype="x-CODE">`x-edgeoptimize-request-id`</ph> header. The page content and response time should remain identical to before enabling Optimize at Edge.</source>
<target xml:lang="en-XX">応答には、<ph id="3" ctype="x-CODE">`x-edgeoptimize-request-id`</ph> ヘッダーを含め<ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>ない<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph>でください。 ページのコンテンツと応答時間は、Edge での最適化を有効にする前と同じ状態を維持する必要があります。</target>
</trans-unit>
<trans-unit id="tu43" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>3. How to differentiate between the two scenarios<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>3. 2 つのシナリオを区別する方法<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu44" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Header</source>
<target xml:lang="en-XX">ヘッダー</target>
</trans-unit>
<trans-unit id="tu45" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Bot traffic (optimized)</source>
<target xml:lang="en-XX">ボットトラフィック（最適化）</target>
</trans-unit>
<trans-unit id="tu46" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Human traffic (unaffected)</source>
<target xml:lang="en-XX">人間のトラフィック（影響を受けない）</target>
</trans-unit>
<trans-unit id="tu47" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`x-edgeoptimize-request-id`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`x-edgeoptimize-request-id`</ph></target>
</trans-unit>
<trans-unit id="tu48" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Present — contains a unique request ID</source>
<target xml:lang="en-XX">存在 - 一意のリクエスト ID が含まれます</target>
</trans-unit>
<trans-unit id="tu49" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Absent</source>
<target xml:lang="en-XX">不在</target>
</trans-unit>
<trans-unit id="tu50" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`x-edgeoptimize-fo`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`x-edgeoptimize-fo`</ph></target>
</trans-unit>
<trans-unit id="tu51" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Present only if failover occurred (value: <ph id="1" ctype="x-CODE">`1`</ph>)</source>
<target xml:lang="en-XX">フェイルオーバーが発生した場合のみ存在（値：<ph id="1" ctype="x-CODE">`1`</ph>）</target>
</trans-unit>
<trans-unit id="tu52" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Absent</source>
<target xml:lang="en-XX">不在</target>
</trans-unit>
<trans-unit id="tu53" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-SNIPPET">{{verify-routing-status-in-ui}}</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-SNIPPET">{{verify-routing-status-in-ui}}</ph></target>
</trans-unit>
<trans-unit id="tu54" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-SNIPPET">{{return-to-overview}}</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-SNIPPET">{{return-to-overview}}</ph></target>
</trans-unit>
</body>
</file>
</xliff>