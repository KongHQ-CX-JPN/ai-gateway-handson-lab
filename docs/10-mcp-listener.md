# 10. MCP Listener

ここでは、すでに存在する複数のMCP ServerをKong Gatewayのプラグインを利用することで、集約しつつ公開する方法を検証します。本手順では、Request Terminationプラグインを利用して複数のモックサーバーを作成し、それをMCP Serverとして集約する方法をとりますが、利用可能なREST APIが複数存在する場合はそちらで代替可能です。

## 設定手順

`./config/kong/10-mcp-listener.yaml` を利用します。設定ファイルの中身は以下のようになっています。

```yaml
_format_version: "3.0"

services:
  # Backend REST API services - mocking via request-termination plugin
  - name: recipe-service
    host: httpbin.org
    port: 80
    protocol: http
    routes:
      - name: recipe-route
        paths:
          - /recipe
        strip_path: true
  - name: cooking-time-service
    host: httpbin.org
    port: 80
    protocol: http
    routes:
      - name: cooking-time-route
        paths:
          - /cooking-time
        strip_path: true
  # MCP listener endpoint - aggregates all conversion-only tools via tag
  - name: mcp-service
    host: httpbin.org
    port: 80
    protocol: http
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
  - name: request-termination
    route: cooking-time-route
    config:
      content_type: application/json
      status_code: 200
      body: |
        {
          "items": [
            {
              "name": "peperoncino",
              "time": "15min"
            },
            {
              "name": "carbonara",
              "time": "20min"
            }
          ]
        }
  # conversion-only: registers this route's endpoint as an MCP tool (no MCP server)
  - name: ai-mcp-proxy
    route: recipe-route
    tags:
      - mcp-tools
    config:
      mode: conversion-only
      tools:
        - description: Get all recipes
          method: GET
          path: /recipe
          annotations:
            title: Get all recipes
  - name: ai-mcp-proxy
    route: cooking-time-route
    tags:
      - mcp-tools
    config:
      mode: conversion-only
      tools:
        - description: Get all cooking time
          method: GET
          path: /cooking-time
          annotations:
            title: Get all cooking time
  # listener: aggregates all plugins tagged with "mcp-tools" into a single MCP server
  - name: ai-mcp-proxy
    route: mcp-route
    config:
      mode: listener
      server:
        tag: mcp-tools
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
   - 適用後に、http://localhost:8000/recipe or http://localhost:8000/cooking-time へアクセスすると参照結果が返却されることが確認できます。
2. 1の手順にて作成したREST APIに対してREST/MCP変換を行うために、conversion-onlyモードを利用する
   - conversion-onlyモードでは、Kong Gatewayで以下のような動作を行います。
     - REST/MCP変換を行うが、MCP Client/Hostからのリクエストは受け付けない（つまり、応答できない）
3. 2の手順で作成した複数のconversion-onlyモードなMCP Serverをlistenerモードにて集約します
   - listenerモードでのツールの集約は、conversion-onlyなプラグインに付与されたTagベースで行うため、必ず設定ください。

Kong Gatewayへ設定を反映します。（decKを利用しますが、GUIで設定いただいても問題ございません）

```sh
export DECK_KONNECT_CONTROL_PLANE_NAME=<コントロールプレーンの名前>
export DECK_KONNECT_TOKEN=<Konnectのトークン(PAT)>
export DECK_OPENAI_API_KEY=<OpenAIのAPIキー>
deck gateway sync ./config/kong/10-mcp-listener.yaml
```

実行結果：

```sh
creating service cooking-time-service
creating service mcp-service
creating service recipe-service
creating route mcp-route
creating route recipe-route
creating route cooking-time-route
creating plugin ai-mcp-proxy for route cooking-time-route
creating plugin request-termination for route cooking-time-route
creating plugin request-termination for route recipe-route
creating plugin opentelemetry (global)
creating plugin ai-mcp-proxy for route mcp-route
creating plugin ai-mcp-proxy for route recipe-route
Summary:
  Created: 12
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
 Tools for recipe
 2 tools

 ❯ 1. Get all cooking time
   2. Get all recipes

 ↑↓ to navigate · Enter to select · Esc to back
```

該当のMCPを利用するような質問をします。

```sh
❯ ペペロンチーノの作り方と調理時間の目安を教えてください。 
  ⎿  ⧉ Selected 117 lines from config/kong/10-mcp-listener.yaml in Visual Studio Code

⏺ レシピと調理時間を同時に取得します。

⏺ recipe - Get all recipes (MCP)
  ⎿  {
       "items": [
         {
     … +17 lines (ctrl+o to expand)

⏺ recipe - Get all cooking time (MCP)
  ⎿  {       
       "items": [
         {                                                                                                                                                                                                                                    
     … +9 lines (ctrl+o to expand)                                                                                                                                                                                                            
                                                                                                                                                                                                                                              
⏺ ペペロンチーノの作り方                                                                                                                                                                                                                      
                                                                                                                                                                                                                                              
  調理時間: 15分                                                                                                                                                                                                                              
   
  手順                                                                                                                                                                                                                                        
                                                                                                                                                                                                                                              
  1. パスタを茹でる                                                                                                                                                                                                                           
    - 大きめの鍋にたっぷりのお湯を沸かし、塩を多めに加える                                                                                                                                                                                    
    - パスタはパッケージ表示より1分短めに茹でてアルデンテに仕上げる                                                                                                                                                                           
  2. ソースを作る（パスタを茹でている間に）
    - 冷たいフライパンにエクストラバージンオリーブオイル、薄切りニンニク、種を抜いた唐辛子を入れる
    - 弱火でじっくり加熱し、ニンニクの香りをオイルに移す
    - ニンニクがうっすらきつね色になったら、茹で汁をお玉1杯分加える
    - フライパンをゆすってオイルと水分を混ぜ合わせる（乳化）
  3. 仕上げ
    - 茹で上がったパスタをフライパンに移し、中火で30秒ほど素早く和える
    - 水分が足りなければ茹で汁を少し足して調整
    - お好みでパセリを散らし、熱いうちに盛り付ける

  ポイント

  - 乳化（オイルと茹で汁を混ぜること）がパスタによく絡むソースの鍵
  - ニンニクを焦がさないよう弱火でゆっくり加熱する
```

結果の確認方法：

- 任意のMCP Client/Hostから作成したMCP Serverが参照できることを確認する（e.g. /mcp, ...）
- MCP Serverを利用するようなタスクを実行する（e.g. ペペロンチーノの作り方と調理時間の目安を教えてください。）
