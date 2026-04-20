# 05. Consistent Hashing

ここでは、特定ヘッダーのハッシュに基づき利用するLLMを使い分ける検証を行います。本手順では、OpenAI社のモデルを複数利用します。

## 設定手順

`./config/kong/05-consistent-hashing.yaml` を利用します。設定ファイルの中身は以下のようになっています。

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
        algorithm: consistent-hashing
        hash_on_header: X-Hashing-Header
      targets:
        - model:
            name: gpt-4o-mini
            provider: openai
            options:
              temperature: 0
          route_type: llm/v1/chat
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

1. 特定ヘッダーのハッシュベースでルーティングを行うためのアルゴリズム（consistent-hashing）を指定する
   - 上記設定例では、X-Hashing-Headerヘッダーの値ベースでルーティングするような設定となっています。十分な数のリクエストを送信し、設定例通りに分散されることを確認します。
2. ルーティング対象のLLMを複数targetsへ定義する
   - 今回の例では、gpt-4o-mini, gpt-4oへハッシュベースでルーティングをする構成になっています。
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
deck gateway sync config/kong/05-consistent-hashing.yaml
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

本例では、Kong Gateway起点でリクエストを送信し、動作を確認します。複数回リクエストを送信し、ヘッダーの値に基づいてルーティングが実行されることを確認します。

```sh
for ((i=0; i<10; i++))
do
  curl --request POST \
    --url http://localhost:8000/v1/chat \
    --header 'content-type: application/json' \
    --header 'X-Hashing-Header: test' \
    --data '{"messages": [{"role": "user","content": "ペペロンチーノの作り方を教えて"}]}'
done
```

別の値にし、別モデルへルーティングされることを確認する。

```sh
for ((i=0; i<10; i++))
do
  curl --request POST \
    --url http://localhost:8000/v1/chat \
    --header 'content-type: application/json' \
    --header 'X-Hashing-Header: some-value' \
    --data '{"messages": [{"role": "user","content": "ペペロンチーノの作り方を教えて"}]}'
done
```

結果の確認方法：

- レスポンスボディーに含まれるモデル名を確認する
- Langfuseにて該当のトレースを確認し、使用されているモデル名を確認する
- Kong GatewayのWorker内でヘッダーの値に基づきルーティングがされることを確認する

ログレベルをDebugへ設定すると、以下のようなログが出力されます（下記ログでは、2728がWorkerに割り当てられたIDとなります。）：

```sh
gateway  | 2026/02/25 14:21:45 [debug] 2728#0: *13822 [lua] http_connect.lua:253: execute_original_func(): poolname: http:otel-collector:4318:nil::nil:::
gateway  | 2026/02/25 14:21:45 [debug] 2728#0: *13802 [lua] http_connect.lua:253: execute_original_func(): poolname: http:otel-collector:4318:nil::nil:::
gateway  | 2026/02/25 14:21:45 [debug] 2728#0: *13822 [lua] traces.lua:146: [otel] exporter sent 9 spans to http://otel-collector:4318/v1/traces
gateway  | 2026/02/25 14:21:45 [debug] 2728#0: *13813 [lua] http_connect.lua:253: execute_original_func(): poolname: http:otel-collector:4318:nil::nil:::
gateway  | 2026/02/25 14:21:45 [debug] 2728#0: *13802 [lua] access_logs.lua:225: [otel] exporter sent 1 access logs to http://otel-collector:4318/v1/logs
gateway  | 2026/02/25 14:21:45 [debug] 2728#0: *13813 [lua] logs.lua:47: [otel] exporter sent 130 logs to http://otel-collector:4318/v1/logs
gateway  | 2026/02/25 14:21:57 [debug] 2726#0: *14851 [lua] init.lua:302: calling patched method 'ai-proxy-advanced:header_filter'
gateway  | 2026/02/25 14:21:57 [debug] 2726#0: *14851 [lua] openai.lua:284: from_format(): converting from openai://llm/v1/chat type to kong
gateway  | 2026/02/25 14:21:57 [debug] 2726#0: *14851 [lua] init.lua:302: calling patched method 'ai-proxy-advanced:body_filter'
gateway  | 2026/02/25 14:21:57 [debug] 2726#0: *14851 [kong] license-counter.lua:22 [ai-proxy-advanced] License usage: model_hours=8760, used_ai_ee_plugin=true
gateway  | 2026/02/25 14:21:57 [debug] 2726#0: *14851 [kong] license-counter.lua:38 [ai-proxy-advanced] Counting LLM license usage
gateway  | 2026/02/25 14:21:57 [debug] 2726#0: *14851 [kong] base.lua:171 [ai-proxy-advanced] sent out response from source: normalize-json-response
gateway  | 2026/02/25 14:21:57 [debug] 2726#0: *14851 [lua] collector.lua:124: collector_build(): [analytics] Attaching raw trace_id of to_hex(trace_id): d5bddcf084fe8fa20a84f2c212a50e62
gateway  | 2026/02/25 14:21:57 [debug] 2726#0: *14851 [kong] init.lua:413 Skipping request count as already counted by AI license counter
gateway  | 2026/02/25 14:21:57 [debug] 2726#0: *14851 [lua] init.lua:302: calling patched method 'ai-proxy-advanced:log'
gateway  | 2026/02/25 14:21:57 [debug] 2726#0: *14851 [kong] health-check.lua:59 [ai-proxy-advanced] target openai:gpt-4o-mini is marked as healthy
gateway  | 2026/02/25 14:21:57 [debug] 2726#0: *14851 [lua] traces.lua:158: log(): [otel] total spans in current request: 9
gateway  | 2026/02/25 14:21:57 [debug] 2726#0: *14851 [lua] logs.lua:64: log(): [otel] total request_logs in current request: 19 total worker_logs in current request: 8
gateway  | 2026/02/25 14:21:57 [debug] 2726#0: *14851 [lua] access_logs.lua:72: format_access_log(): [otel] formatting access log in current request
gateway  | 2026/02/25 14:21:57 [debug] 2726#0: *14851 [lua] access_logs.lua:61: to_decimal(): [otel] failed to convert '8.64s' to decimal number
gateway  | 2026/02/25 14:21:57 [debug] 2726#0: *14851 [lua] access_logs.lua:61: to_decimal(): [otel] failed to convert '4ms' to decimal number
gateway  | 2026/02/25 14:21:57 [debug] 2726#0: *14851 [kong] exporter.lua:527 [prometheus] ingesting ai_metrics for use_case: proxy
gateway  | 2026/02/25 14:21:57 [debug] 2726#0: *14851 [lua] instrumentation.lua:395: runloop_log_after(): [tracing] collected 9 spans:
```
