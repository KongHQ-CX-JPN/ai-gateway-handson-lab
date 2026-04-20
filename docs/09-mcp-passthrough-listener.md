# 09. MCP Passthrough Listener

ここでは、既存のMCP ServerをKong Gatewayのプラグインを通して利用する方法を検証します。本手順では、[08-mcp-conversion-listener.yaml](../config/kong/08-mcp-conversion-listener.yaml)にて作成したモックのAPIによるMCP Serverを3rd PartyのMCP Serverとみなしますが、利用可能なMCP Serverが存在する場合はそちらで代替可能です。

## 設定手順

`./config/kong/09-mcp-passthrough-listener.yaml` を利用します。設定ファイルの中身は以下のようになっています。

```yaml
_format_version: "3.0"

services:
  # Backend REST API service - mocking via request-termination plugin
  - name: recipe-service
    host: httpbin.org
    port: 80
    protocol: http
    routes:
      - name: recipe-route
        paths:
          - /recipe
        strip_path: true
  # Internal MCP server - Kong converts REST to MCP (conversion-listener)
  - name: 3rd-party-mcp-service
    url: http://localhost:8000
    routes:
      - name: 3rd-party-mcp-route
        paths:
          - /3rd-party-mcp
        strip_path: true
  # Public MCP endpoint - Kong proxies to the internal MCP server (passthrough-listener)
  - name: mcp-service
    url: http://localhost:8000/3rd-party-mcp
    routes:
      - name: mcp-route
        paths:
          - /mcp
        strip_path: true

plugins:
  - name: request-termination
    route: recipe-route
    config:
      content_type: application/json
      status_code: 200
      body: |
        {
          "items": [
            {
              "name": "peperoncino",
              "description": "まず、大きめの鍋にたっぷりのお湯を沸かし、海のような塩気を感じるくらい多めの塩を加えてパスタを茹で始めます。茹で時間は、パッケージの表示より1分ほど短めにして「アルデンテ」に仕上げるのがコツです。パスタを茹でている間に、冷えたフライパンにエクストラバージンオリーブオイル、薄切りにしたニンニク、そして種を抜いた唐辛子を入れます。ここで火をつけ、弱火でじっくりと加熱してください。ゆっくり温度を上げることで、ニンニクを焦がさずに香りをしっかりとオイルに移すことができます。ニンニクがうっすらときつね色になってきたら、パスタの茹で汁をお玉一杯分ほどフライパンに加え、フライパンをゆすってオイルと水分をよく混ぜ合わせます。これが「乳化」というプロセスで、パスタによく絡む滑らかなソースになります。パスタが茹で上がったら、そのままフライパンに移し、中火で30秒ほど手早く和えてソースを全体に染み込ませます。もし水分が足りないと感じたら、茹で汁を少し足して調整してください。最後に、お好みで刻んだパセリを散らして、熱いうちに盛り付ければ完成です。"
            },
            {
              "name": "carbonara",
              "description": "濃厚でクリーミーなカルボナーラを作るには、まず大きめの鍋にお湯を沸かし、塩を加えてパスタを茹で始めます。パスタを茹でている間に、ボウルに卵（全卵1個と卵黄1個がおすすめ）と、たっぷりの粉チーズ、それに粗挽きの黒胡椒を混ぜ合わせて「卵液」を作っておきます。次に、冷たいフライパンにオリーブオイルを少し引き、細切りにしたパンチェッタやベーコンを入れて中火でじっくり炒めます。脂が溶け出してカリッとしてきたら、一度火を止めてフライパンの温度を少し下げておきましょう。パスタが茹で上がったら、お湯を切ってフライパンに移し、ベーコンの旨味が詰まった脂と手早く和えます。ここで最大のポイントは、火を止めたまま、あるいはごく弱火の状態で先ほどの卵液をフライパンに加えることです。余熱を利用しながら、パスタと卵液、そして少量の茹で汁を素早く混ぜ合わせることで、卵が固まらずにとろりとしたソースに仕上がります。もしソースが固まりそうなら茹で汁を足し、逆にさらさらすぎる場合はごく弱火にかけて、絶妙なとろみがつくまで混ぜ続けてください。全体がクリーミーにまとまったらすぐにお皿に盛り付け、仕上げに追い胡椒を振れば完成です。"
            }
          ]
        }
  # conversion-listener: exposes the REST API as an MCP server
  - name: ai-mcp-proxy
    route: 3rd-party-mcp-route
    config:
      mode: conversion-listener
      tools:
        - description: Get all recipes
          method: GET
          path: /recipe
          annotations:
            title: Get all recipes
  # passthrough-listener: proxies MCP traffic to the upstream MCP server as-is
  - name: ai-mcp-proxy
    route: mcp-route
    config:
      mode: passthrough-listener
  - name: opentelemetry
    config:
      traces_endpoint: http://otel-collector:4318/v1/traces
      logs_endpoint: http://otel-collector:4318/v1/logs
      access_logs_endpoint: http://otel-collector:4318/v1/logs
      metrics:
        endpoint: http://otel-collector:4318/v1/metrics
        push_interval: 20
        enable_ai_metrics: true
        enable_bandwidth_metrics: true
        enable_latency_metrics: true
        enable_request_metrics: true
        enable_upstream_health_metrics: true
        enable_consumer_attribute: true
```

いくつかポイントを解説します。

1. Request TerminationプラグインでREST APIのモックを作成する
   - 再現可能な環境を用意する目的で、本手順ではRequest Terminationプラグインを利用し、簡易的な参照APIのモックを作成しています。
   - 適用後に、http://localhost:8000/recipe へアクセスすると参照結果が返却されることが確認できます。
2. 作成済みのREST APIをMCP Serverとして公開可能にするために、conversion-listenerモードを利用する
   - conversion-listenerモードでは、Kong Gatewayで以下のような動作を行います。
     - RESTで公開されたパスをMCP Serverとして公開する
     - MCP ClientからのMCPプロトコルでの通信をRESTへ変換し、ツール呼び出しを行う
3. 2の手順にて作成したMCP Serverをすでに存在するMCP ServerとみなしそれをKong Gatewayで統一管理するために、passthrough-listenerモードを利用する
   - passthrough-listenerモードでは、Kong Gatewayで以下のような動作を行います。
     - MCPプロトコルのアクセスをUpstreamのMCP Serverへそのまま転送する（REST/MCP変換などは実施しない）

繰り返しになりますが、再現可能な手順のためにKong Gatewayにて作成済みのMCP Serverを再度Kong Gatewayで公開するような動作をしております。
使用可能なMCP Serverが存在する場合には、そちらを利用される方が本質的かと思われますため、必要に応じて修正いただければと思います。

Kong Gatewayへ設定を反映します。（decKを利用しますが、GUIで設定いただいても問題ございません）

```sh
export DECK_KONNECT_CONTROL_PLANE_NAME=<コントロールプレーンの名前>
export DECK_KONNECT_TOKEN=<Konnectのトークン(PAT)>
export DECK_OPENAI_API_KEY=<OpenAIのAPIキー>
deck gateway sync ./config/kong/09-mcp-passthrough-listener.yaml
```

実行結果：

```sh
creating service mcp-service
creating service 3rd-party-mcp-service
creating service recipe-service
creating route 3rd-party-mcp-route
creating route mcp-route
creating route recipe-route
creating plugin request-termination for route recipe-route
creating plugin ai-mcp-proxy for route mcp-route
creating plugin opentelemetry (global)
creating plugin ai-mcp-proxy for route 3rd-party-mcp-route
Summary:
  Created: 10
  Updated: 0
  Deleted: 0
```

## 検証手順

本例では、Claude CodeをMCP Client/Hostとして利用します。任意のツールをご利用ください。MCP Serversの設定を行います。

~/.claude.jsonの設定例（該当箇所のみ抜粋）：

```json
"mcpServers": {
    "recipe": {
      "type": "http",
      "url": "http://localhost:8000/mcp"
  }
}
```

MCPの一覧としてKong Gatewayにて公開したRemote MCP Serverが含まれることを確認する。以下は、Claude Codeのセッション内ターミナルでの出力例です。

```sh
❯ /mcp                                                                                                                                                                                                                                        
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 Manage MCP servers                                                                                                                                                                                                                           
 1 server                                                                                                                                                                                                                                     

   Local MCPs (/Users/shuhei.kawamura/.claude.json [project: /Users/shuhei.kawamura/work/customer/ricoh])                                                                                                                                     
 ❯ recipe · ✔ connected                                                                                                                                                                                                                       
                                                                                                                                                                                                                                              
 https://code.claude.com/docs/en/mcp for help  
```

該当のMCPを利用するような質問をします。

```sh
❯ ペペロンチーノの作り方を教えてください                                                                                                                                                                                                      
                                                                                                                                                                                                                                              
⏺ recipe - Get all recipes (MCP)                                                                                                                                                                                                              
  ⎿  {                                                                                                                                                                                                                                        
       "items": [       
         {                                                                                                                                                                                                                                    
     … +17 lines (ctrl+o to expand)                                                                                                                                                                                                           
                                                                                                                                                                                                                                              
⏺ ペペロンチーノの作り方                                                                                                                                                                                                                      
                                                                                                                                                                                                                                              
  大きめの鍋にたっぷりのお湯を沸かし、海のような塩気を感じるくらい多めの塩を加えてパスタを茹で始めます。茹で時間はパッケージの表示より1分ほど短めにして「アルデンテ」に仕上げるのがコツです。                                                 
                                                                                                                                                                                                                                              
  ---
  ニンニクと唐辛子の香りを出す                                                                                                                                                                                                                
                                                                                                                                                                                                                                              
  パスタを茹でている間に、冷えたフライパンにエクストラバージンオリーブオイル、薄切りにしたニンニク、種を抜いた唐辛子を入れます。そこで火をつけ、弱火でじっくり加熱してください。                                                              
                                                                                                                                                                                                                                              
  ゆっくり温度を上げることで、ニンニクを焦がさずに香りをしっかりオイルに移せます。

  ---
  乳化させる

  ニンニクがうっすらきつね色になってきたら、パスタの茹で汁をお玉一杯分フライパンに加え、フライパンをゆすってオイルと水分をよく混ぜ合わせます。これが「乳化」で、パスタによく絡む滑らかなソースになります。

  ---
  仕上げ

  パスタが茹で上がったらそのままフライパンに移し、中火で30秒ほど手早く和えてソースを全体に染み込ませます。水分が足りなければ茹で汁を少し足して調整してください。

  最後にお好みで刻んだパセリを散らして、熱いうちに盛り付ければ完成です。
```

結果の確認方法：

- 任意のMCP Client/Hostから作成したMCP Serverが参照できることを確認する（e.g. /mcp, ...）
- MCP Serverを利用するようなタスクを実行する（e.g. ペペロンチーノの作り方を教えてください）
