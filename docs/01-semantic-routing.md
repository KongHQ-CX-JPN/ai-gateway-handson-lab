# 01. Semantic Routing

ここでは、意味に基づき利用するLLMを使い分ける検証を行います。本手順では、OpenAI社のモデルを複数利用します。

## 設定手順

`./config/kong/01-semantic-routing.yaml` を利用します。設定ファイルの中身は以下のようになっています。

```yaml
_format_version: "3.0"

services:
  - name: llm-service
    url: https://httpbin.org
    routes:
      - name: llm-route
        protocols: [http, https]
        paths:
          - /v1
        strip_path: true

plugins:
  - name: ai-proxy-advanced
    route: llm-route
    config:
      # 意味ベースでルーティングするための埋め込みモデルと
      # その埋め込み結果を保存するためのVectorDB(Redis)を指定する
      embeddings:
        auth:
          header_name: Authorization
          header_value: Bearer ${{ env "DECK_OPENAI_API_KEY" }}
        model:
          name: text-embedding-3-small
          provider: openai
      vectordb:
        dimensions: 1024
        distance_metric: cosine
        strategy: redis
        threshold: 0.7
        redis:
          host: redis
          port: 6379
          password: myredissecret
      # 意味ベースでのルーティングを行う
      balancer:
        algorithm: semantic
      # ルーティング先のLLMを指定する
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
          description: 料理のレシピを書くスペシャリストです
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
          description: ユーモアが効いた文章を書くスペシャリストです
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

1. 意味ベースでルーティングを行うための埋め込みモデルを指定する
   - 本ルーティングは、descriptionに記載された説明とpromptの類似度を比較することでルーティングを実現します。
   - この類似度評価を行うための埋め込みモデル、ならびにその結果を保存するためのVectorStoreとしてRedis / pgvector が必要ですが、本例ではRedisを使用しています。
2. ルーティング対象のLLMを複数targetsへ定義する
   - 今回の例では、gpt-4o-mini, gpt-4oへ意味ベースでルーティングをする構成になっています。
   - ここのルーティング先はご自身の環境に合わせて修正いただければ幸いです。
   - 参考：
     - AI Proxy Advanced, Bedrockの使用例：https://developer.konghq.com/plugins/ai-proxy-advanced/examples/bedrock-chat-route/
     - AI Proxy Advanced, Azure OpenAIの使用例：https://developer.konghq.com/plugins/ai-proxy-advanced/examples/azure-chat-route/
3. OpenTelemetryプラグイン
   - 本例では、OpenTelemetry Collectorへ各種テレメトリーデータを集約するような作りになっています。Collectorを介さずにLangfuseへ直接トレースを送信する場合には、traces_endpointの書き換えとheadersの追加をお願いいたします。

Kong Gatewayへ設定を反映します。（decKを利用しますが、GUIで設定いただいても問題ございません）

```sh
export DECK_KONNECT_CONTROL_PLANE_NAME=<コントロールプレーンの名前>
export DECK_KONNECT_TOKEN=<Konnectのトークン(PAT)>
export DECK_OPENAI_API_KEY=<OpenAIのAPIキー>
deck gateway sync config/kong/01-semantic-routing.yaml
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

ケース1. 料理に関することを問い合わせ、gpt-4o-miniが選択されることを確認する

```sh
curl --request POST \
  --url http://localhost:8000/v1/chat \
  --header 'content-type: application/json' \
  --data '{"messages": [{"role": "user","content": "ペペロンチーノの作り方を教えて"}]}'
```

結果の確認方法：

- レスポンスボディーに含まれるモデル名を確認する
- Langfuseにて該当のトレースを確認し、使用されているモデル名を確認する

ケース2. 面白いことについて問い合わせ、gpt-4oが選択されることを確認する

```sh
curl --request POST \
  --url http://localhost:8000/v1/chat \
  --header 'content-type: application/json' \
  --data '{"messages": [{"role": "user","content": "ITにまつわる面白い話を教えてください"}]}'
```

結果の確認方法：

- レスポンスボディーに含まれるモデル名を確認する
- Langfuseにて該当のトレースを確認し、使用されているモデル名を確認する

## 補足内容

### config.vectordb.threshold, distance_metric は適宜調整をする

本パラメータによって、description, promptの類似度評価の結果の扱い方、および評価方法が変わります。
例では、Cosine類似度を用いた評価を採用していますが、そのほかにもEuclidean（ユークリッド距離 | 2点間の距離に基づく評価）が選択可能です。

また、Cos類似度の場合、thresholdは高い（1に近い）ほど類似度が高く評価されるため、緩くルーティングしたい場合にはこの値を小さくすると良いです。（厳しく評価する場合には値をさらに大きくすると良いが、厳密にしすぎると意図通りにルーティングされない可能性もあります）
