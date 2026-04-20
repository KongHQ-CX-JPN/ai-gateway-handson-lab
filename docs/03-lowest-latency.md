# 03. Lowest Latency

ここでは、レイテンシ統計に基づき利用するLLMを使い分ける検証を行います。本手順では、OpenAI社のモデルを複数利用します。

## 設定手順

`./config/kong/03-lowest-latency.yaml` を利用します。設定ファイルの中身は以下のようになっています。

```yaml
_format_version: "3.0"

services:
  - name: llm-service
    url: https://httpbin.org
    routes:
      - name: llm-route
        protocols: [http, https]
        paths:
          - /v1/chat
        strip_path: true

plugins:
  - name: ai-proxy-advanced
    route: llm-route
    config:
      balancer:
        algorithm: lowest-latency
        latency_strategy: e2e
      targets:
        - model:
            name: gpt-4o-mini
            provider: openai
            options:
              temperature: 0
          route_type: llm/v1/chat
          weight: 2
          auth:
            header_name: Authorization
            header_value: Bearer ${{ env "DECK_OPENAI_API_KEY" }}
          logging:
            log_payloads: true
            log_statistics: true
        - model:
            name: gpt-4o
            provider: openai
            options:
              max_tokens: 1024
              temperature: 0.8
          route_type: llm/v1/chat
          weight: 2
          auth:
            header_name: Authorization
            header_value: Bearer ${{ env "DECK_OPENAI_API_KEY" }}
          logging:
            log_payloads: true
            log_statistics: true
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

1. レイテンシベースでルーティングを行うためのアルゴリズム（lowest-latency）を指定する
   - Kong Gateway内の各WorkerでEWMA(Exponentially Weighted Moving Average)スコアが算出できる程度（手元の環境では、30リクエスト程度）のリクエストを送ると、その後のリクエストでレイテンシベースで判定されるようになります。
   - EWMAスコアは、Kongのログレベルをdebugに設定するとログから確認することができます。
   - ログの例：

    ```sh
    gateway  | 2026/02/25 13:26:22 [debug] 2725#0: *6974 [kong] balance.lua:66 [ai-proxy-advanced] stashing the request body table for later recovery from parse-request
    gateway  | 2026/02/25 13:26:22 [debug] 2725#0: *6974 [kong] ewma.lua:185 [ai-proxy-advanced] get ewma score: 6.4146516176818e-27
    gateway  | 2026/02/25 13:26:22 [debug] 2725#0: *6974 [kong] normalize-request.lua:115 [ai-proxy-advanced] using request body from source: parse-request
    gateway  | 2026/02/25 13:26:22 [debug] 2725#0: *6974 [lua] openai.lua:307: to_format(): converting from kong type to openai/llm/v1/chat
    ```

2. ルーティング対象のLLMを複数targetsへ定義する
   - 今回の例では、gpt-4o-mini, gpt-4oへレイテンシベースでルーティングをする構成になっています。
   - ここのルーティング先はご自身の環境に合わせて修正いただければ幸いです。
   - 参考：
     - AI Proxy Advanced, Bedrockの使用例：https://developer.konghq.com/plugins/ai-proxy-advanced/examples/bedrock-chat-route/
     - AI Proxy Advanced, Azure OpenAIの使用例：https://developer.konghq.com/plugins/ai-proxy-advanced/examples/azure-chat-route/
3. OpenTelemetryプラグイン
   - 本例では、OpenTelemetry Collectorへ各種テレメトリーデータを集約するような作りになっています。

Kong Gatewayへ設定を反映します。（decKを利用しますが、GUIで設定いただいても問題ございません）

```sh
export DECK_KONNECT_CONTROL_PLANE_NAME=<コントロールプレーンの名前>
export DECK_KONNECT_TOKEN=<Konnectのトークン(PAT)>
export DECK_OPENAI_API_KEY=<OpenAIのAPIキー>
deck gateway sync config/kong/03-lowest-latency.yaml
```

実行結果：

```sh
creating service llm-service
creating route llm-route
creating plugin opentelemetry (global)
creating plugin ai-proxy-advanced for route llm-route
Summary:
  Created: 4
  Updated: 0
  Deleted: 0
```

## 検証手順

本例では、Kong Gateway起点でリクエストを送信し、動作を確認します。複数回リクエストを送信し、レイテンシ統計に基づいてルーティングが実行されることを確認します。

```sh
for ((i=0; i<30; i++))
do
  curl --request POST \
    --url http://localhost:8000/v1/chat \
    --header 'content-type: application/json' \
    --data '{"messages": [{"role": "user","content": "ペペロンチーノの作り方を教えて"}]}'
done
```

結果の確認方法：

- レスポンスボディーに含まれるモデル名を確認する
- Langfuseにて該当のトレースを確認し、使用されているモデル名を確認する
