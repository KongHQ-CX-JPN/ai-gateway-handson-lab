# 02. Least Connection

ここでは、接続数に基づき利用するLLMを使い分ける検証を行います。本手順では、OpenAI社のモデルを複数利用します。

## 設定手順

`./config/kong/02-least-connection.yaml` を利用します。設定ファイルの中身は以下のようになっています。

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
        algorithm: least-connections
        retries: 3
        failover_criteria:
          - error
          - timeout
          - http_429
          - non_idempotent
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

1. 接続数ベースでルーティングを行うためのアルゴリズム（least-connections）を指定する
   - 本ルーティングは、進行中の接続数に基づいてルーティングを実現します。
2. ルーティング対象のLLMを複数targetsへ定義する
   - 今回の例では、gpt-4o-mini, gpt-4oへ接続数ベースでルーティングをする構成になっています。
   - ここのルーティング先はご自身の環境に合わせて修正いただければ幸いです。
   - 参考：
     - AI Proxy Advanced, Bedrockの使用例: https://developer.konghq.com/plugins/ai-proxy-advanced/examples/bedrock-chat-route/
     - AI Proxy Advanced, Azure OpenAIの使用例: https://developer.konghq.com/plugins/ai-proxy-advanced/examples/azure-chat-route/
3. OpenTelemetryプラグイン
   - 本例では、OpenTelemetry Collectorへ各種テレメトリーデータを集約するような作りになっています。

Kong Gatewayへ設定を反映します。（decKを利用しますが、GUIで設定いただいても問題ございません）

```sh
export DECK_KONNECT_CONTROL_PLANE_NAME=<コントロールプレーンの名前>
export DECK_KONNECT_TOKEN=<Konnectのトークン(PAT)>
export DECK_OPENAI_API_KEY=<OpenAIのAPIキー>
deck gateway sync config/kong/02-least-connection.yaml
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

本例では、Kong Gateway起点でリクエストを送信し、動作を確認します。

複数回リクエストを送信し、接続数に基づいてルーティングが実行されることを確認します。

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
