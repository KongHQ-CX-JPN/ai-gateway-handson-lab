# 07. Priority Routing

ここでは、優先度（weight）に基づくルーティングとフェイルオーバーを検証します。weightの高いターゲットから順に試行し、失敗した場合は次のターゲットへ切り替える動作を確認します。本手順では、OpenAI社のモデルを複数利用します。

## 設定手順

`./config/kong/07-priority-routing.yaml` を利用します。設定ファイルの中身は以下のようになっています。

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
        algorithm: priority
        failover_criteria:
          - error
          - http_403
          - http_404
          - http_429
          - http_500
          - http_502
          - http_503
          - http_504
          - invalid_header
          - non_idempotent
          - timeout
      targets:
        # Primary target: intentionally invalid model name to demonstrate failover
        - model:
            name: gpt-4o-mini-NOT-EXIST
            provider: openai
            options:
              temperature: 0
          route_type: llm/v1/chat
          auth:
            header_name: Authorization
            header_value: Bearer ${{ env "DECK_OPENAI_API_KEY" }}
          weight: 90
          logging:
            log_payloads: true
            log_statistics: true
        # Fallback target
        - model:
            name: gpt-4o
            provider: openai
            options:
              max_tokens: 1024
              temperature: 0.8
          route_type: llm/v1/chat
          auth:
            header_name: Authorization
            header_value: Bearer ${{ env "DECK_OPENAI_API_KEY" }}
          weight: 20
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

1. 重みベースでルーティングを行うためのアルゴリズムを指定する
   - 本ルーティングは、ターゲットに指定されている各LLMの重みに基づきルーティングを行います。weightが高い方から試行し、接続できない場合はよりweightが低いLLMへ接続を試行します。
   - 本例では、試験をしやすいようにfailover_criteriaを複数設定しています。
2. ルーティング対象のLLMを複数targetsへ定義する
   - 今回の例では、gpt-4o-mini, gpt-4oへ重みベースでルーティングをする構成になっています。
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
deck gateway sync config/kong/07-priority-routing.yaml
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

本例では、Kong Gateway起点でリクエストを送信し、動作を確認します。Failoverの動作を確認するために、存在しないモデル名をリクエストし、意図的にfailover_criteria(`http_404`)を発生させます。

```sh
curl --request POST \
  --url http://localhost:8000/v1/chat \
  --header 'content-type: application/json' \
  --data '{"messages": [{"role": "user","content": "ペペロンチーノの作り方を教えて"}]}'
```

結果の確認方法：

- レスポンスボディーに含まれるモデル名を確認する
- Langfuseにて該当のトレースを確認し、使用されているモデル名を確認する
