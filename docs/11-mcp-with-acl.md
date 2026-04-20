# 11. MCP with ACL

ここでは、AI エージェントからツール呼び出しをする際にエンドユーザーに応じた制限がかけられることを検証します。本手順では、Key Authプラグインを利用してエンドユーザーを認証後、Kong Gateway内のConsumerオブジェクトへマッピングを行い、そのConsumerが所属しているGroup情報に基づき使用可能なツールの制限を設けます。そのほかのコンポーネントがなくても再現可能なようにKey Authを題材としていますが、必要に応じてIdentity Providerと連携し、OIDCプラグインを用いても良いです。（設定される際は、例が提示可能なためお気軽にお声がけください）

## 設定手順

`./config/kong/11-mcp-with-acl.yaml` を利用します。設定ファイルの中身は以下のようになっています。

```yaml
_format_version: "3.0"

services:
  # Backend REST API service (mock via request-termination)
  - name: recipe-service
    host: httpbin.org
    port: 80
    protocol: http
    routes:
      - name: recipe-route
        paths:
          - /recipe
        strip_path: true
  # MCP endpoint with ACL: only consumers in allowed groups can call specific tools
  - name: mcp-service
    url: http://localhost:8000
    routes:
      - name: mcp-route
        paths:
          - /mcp
        strip_path: true

consumer_groups:
  - name: admin
  - name: developer

consumers:
  - username: alice
    groups:
      - name: admin
    keyauth_credentials:
      - key: alice-key
  - username: bob
    groups:
      - name: developer
    keyauth_credentials:
      - key: bob-key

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
  - name: ai-mcp-proxy
    route: mcp-route
    config:
      mode: conversion-listener
      include_consumer_groups: true
      default_acl:
        - scope: tools
          allow:
            - admin
      tools:
        - description: Get all recipes
          method: GET
          path: /recipe
          annotations:
            title: Get all recipes
  - name: key-auth
    route: recipe-route
    config:
      key_names:
        - apikey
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
2. 1の手順にて作成したREST APIに対してREST/MCP変換を行うために、conversion-listenerモードを利用する
   - `include_consumer_groups: true` を設定することで、リクエスト元のConsumerが所属するグループ情報をプラグインが参照できるようになります。
   - `default_acl` にて、ツール呼び出しを許可するグループを指定します。本例では `admin` グループのみがツール呼び出し可能な設定となっています。

Kong Gatewayへ設定を反映します。（decKを利用しますが、GUIで設定いただいても問題ございません）

```sh
export DECK_KONNECT_CONTROL_PLANE_NAME=<コントロールプレーンの名前>
export DECK_KONNECT_TOKEN=<Konnectのトークン(PAT)>
export DECK_OPENAI_API_KEY=<OpenAIのAPIキー>
deck gateway sync ./config/kong/11-mcp-with-acl.yaml
```

実行結果：

```sh
creating consumer bob
creating consumer alice
creating consumer-group developer
creating consumer-group admin
creating service recipe-service
creating service mcp-service
creating key-auth e-key for consumer alice
creating key-auth b-key for consumer bob
creating route recipe-route
creating route mcp-route
creating consumer-group-consumer alice
creating consumer-group-consumer bob
creating plugin request-termination for route recipe-route
creating plugin key-auth for route recipe-route
creating plugin opentelemetry (global)
creating plugin ai-mcp-proxy for route mcp-route
Summary:
  Created: 16
  Updated: 0
  Deleted: 0
```

## 検証手順

本例では、Claude CodeをMCP Client/Hostとして利用します。任意のツールをご利用ください。
MCP Serversの設定を行います。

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

該当のMCPを利用するような質問をしますが、設定した認証情報に基づき使用可能なツールが異なることをご確認ください。

```sh
❯ ペペロンチーノの作り方と調理時間の目安を教えてください。 
  ⎿  ⧉ Selected 117 lines from config/kong/11-mcp-with-acl.yaml in Visual Studio Code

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
