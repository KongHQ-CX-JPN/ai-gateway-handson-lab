# 12. AI Rate Limiting Advanced

ここでは、LLMの利用に制限をかけることで意図しないトークンの過剰使用を防止することを目的に、AI Rate Limiting Advancedプラグインを検証します。

## 設定手順

`./config/kong/12-ai-rate-limiting-advanced.yaml` を利用します。設定ファイルの中身は以下のようになっています。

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
  - name: ai-rate-limiting-advanced
    route: llm-route
    config:
      tokens_count_strategy: total_tokens # completion_tokens, cost, prompt_tokens
      llm_providers:
        - name: openai
          limit:
            - 100
          window_size:
            - 60
      strategy: redis
      sync_rate: 0
      namespace: rate-limiting
      redis:
        host: kong-redis
      identifier: ip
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

1. AI Rate Limiting Advancedプラグインを使って流量制限を設定する
   - 設定例では、確認がしやすいように1分間に100トークンを上限として設定しています。また、カウント対象はcompletion_tokens, cost, prompt_tokensから選択できるため、ユースケースに合わせてご選択ください。（ほとんどの場合は、total_tokens, costとなるはずです）
   - 本設定例では `strategy: redis` を使用しており、Docker Composeで起動している `kong-redis`（ポート6380）をカウンタストレージとして利用しています。
   - 本番ユースでは、Kong GatewayのData Planeは冗長化されていることが多く、その場合はローカルにカウンタストレージを保存するとリクエストに対してカウンタが正しく反映されない可能性があるため、Redisなどの共有ストレージに配置することを推奨します。

次に、作成したファイルを元にKong Gatewayへ設定を反映します。

```sh
export DECK_KONNECT_CONTROL_PLANE_NAME=<コントロールプレーンの名前>
export DECK_KONNECT_TOKEN=<Konnectのトークン(PAT)>
export DECK_OPENAI_API_KEY=<OpenAIのAPIキー>
deck gateway sync ./config/kong/12-ai-rate-limiting-advanced.yaml
```

実行結果：

```sh
creating service llm-service
creating route llm-route
creating plugin ai-rate-limiting-advanced for route llm-route
creating plugin opentelemetry (global)
creating plugin ai-proxy-advanced for route llm-route
Summary:
  Created: 5
  Updated: 0
  Deleted: 0
```

## 検証手順

以下のようにリクエストを送信します。

```sh
for ((i=0; i<3; i++))
do
  curl --request POST \
    --url http://localhost:8000/v1/chat \
    --header 'content-type: application/json' \
    --data '{"messages": [{"role": "user","content": "ペペロンチーノの作り方を教えて"}]}'
done
```

結果例：

```sh
{
  "id": "chatcmpl-DHMqMNiwWnH5hbTHiyeEorQzd5jq0",
  "object": "chat.completion",
  "created": 1773031758,
  "model": "gpt-4o-mini-2024-07-18",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "ペペロンチーノはシンプルで美味しいイタリアのパスタ料理です。以下に基本的な作り方を紹介します。\n\n### 材料（2人分）\n- スパゲッティ：160g\n- にんにく：2～3片（薄切り）\n- 赤唐辛子：1～2本（お好みで）\n- オリーブオイル：大さじ4\n- 塩：適量\n- パセリ（みじん切り）：お好みで\n- 黒胡椒：お好みで\n\n### 作り方\n1. **パスタを茹でる**  \n   大きな鍋に水を入れ、塩を加えて沸騰させます。沸騰したらスパゲッティを入れ、パッケージの指示に従ってアルデンテに茹でます。\n\n2. **ソースを作る**  \n   パスタが茹で上がる少し前に、フライパンにオリーブオイルを入れ、中火で熱します。  \n   にんにくを加え、香りが立つまで炒めます（焦がさないように注意）。  \n   赤唐辛子を加え、さらに1分ほど炒めます。\n\n3. **パスタを合わせる**  \n   茹で上がったスパゲッティをフライパンに移し、オリーブオイルとにんにく、唐辛子とよく絡めます。  \n   必要に応じて、茹で汁を少し加えて全体を混ぜます。\n\n4. **仕上げ**  \n   お好みでみじん切りのパセリや黒胡椒を加え、全体をよく混ぜます。  \n   皿に盛り付けて、完成です。\n\n### ポイント\n- にんにくは焦がさないように注意してください。香ばしさが失われてしまいます。\n- 唐辛子の量はお好みで調整してください。辛さが苦手な方は少なめに。\n- パスタの茹で汁を加えることで、ソースがよりクリーミーになります。\n\nシンプルながらも風味豊かなペペロンチーノを楽しんでください！",
        "refusal": null,
        "annotations": []
      },
      "logprobs": null,
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 20,
    "completion_tokens": 531,
    "total_tokens": 551,
    "prompt_tokens_details": {
      "cached_tokens": 0,
      "audio_tokens": 0
    },
    "completion_tokens_details": {
      "reasoning_tokens": 0,
      "audio_tokens": 0,
      "accepted_prediction_tokens": 0,
      "rejected_prediction_tokens": 0
    }
  },
  "service_tier": "default",
  "system_fingerprint": "fp_6bedc898d2"
}
{"message":"AI token rate limit exceeded for provider(s): openai"}{"message":"AI token rate limit exceeded for provider(s): openai"}
```

2回目でprompt, completionの合計値が100を超えているためレート制限となり、429がクライアントに返却されることが確認できた。

結果の確認方法：

- 複数回リクエストを送信し、指定のWindow内に設定値以上のリクエストを送信し、429が返却されることを確認する
