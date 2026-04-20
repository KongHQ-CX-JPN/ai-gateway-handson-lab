# Kong AI Gateway Features

Kong AI Gateway の各種機能を検証するためのローカル開発環境です。Docker Compose を用いて Kong Gateway（データプレーン）とオブザーバビリティ基盤（OpenTelemetry Collector / Langfuse / Prometheus / Loki / Tempo / Grafana）を一括起動できます。

## 前提条件

- Docker / Docker Compose がインストールされていること
- [Kong Konnect](https://konghq.com/products/kong-konnect) のアカウントを保有していること
- `deck` CLI がインストールされていること（設定適用に使用）

## セットアップ

### 1. 環境変数の設定

リポジトリルートの `.env` を編集し、Kong Konnect のコントロールプレーン ID を設定します。

```sh
CONTROL_PLANE_ID=<your-cp-id>
```

### 2. Kong Konnect でデータプレーンを作成する

Kong Konnect の UI から新しいデータプレーンを作成し、発行される **クラスタ証明書（cluster.crt）** と **秘密鍵（cluster.key）** を以下のパスに配置します。

```sh
config/kong/certs/cluster.crt
config/kong/certs/cluster.key
```

### 3. サービスの起動

```sh
docker compose up -d
```

## 構成サービス一覧

| サービス             | コンテナ名        | ポート                                                | 概要                                                                              |
| -------------------- | ----------------- | ----------------------------------------------------- | --------------------------------------------------------------------------------- |
| Kong Gateway         | `kong`            | 8000（プロキシ）, 8100（ステータス API）              | Kong Gateway データプレーン                                                       |
| OTel Collector       | `otel-collector`  | 4317（gRPC）, 4318（HTTP）, 8889（Prometheus scrape） | Kong からテレメトリーデータを受け取り Langfuse / Tempo / Loki / Prometheus へ転送 |
| Langfuse Web         | `langfuse-web`    | 3000                                                  | LLM オブザーバビリティ UI。OTel 経由で Kong のトレースを可視化                    |
| Langfuse Worker      | `langfuse-worker` | -                                                     | Langfuse のバックグラウンド処理ワーカー                                           |
| ClickHouse           | `clickhouse`      | 8123（HTTP）, 9000（native）                          | Langfuse のイベントデータストア                                                   |
| MinIO                | `minio`           | 9090（S3 API）, 9091（コンソール）                    | Langfuse のオブジェクトストレージ（S3 互換）                                      |
| Redis（Langfuse 用） | `redis`           | 6379                                                  | Langfuse のキューおよびキャッシュ                                                 |
| Redis（Kong 用）     | `kong-redis`      | 6380                                                  | AI Rate Limiting Advanced プラグイン用                                            |
| PostgreSQL           | `postgres`        | 5432                                                  | Langfuse のメタデータ DB                                                          |
| Prometheus           | `prometheus`      | 9090                                                  | OTel Collector からメトリクスをスクレイプ                                         |
| Loki                 | `loki`            | 3100                                                  | ログ収集・保存                                                                    |
| Tempo                | `tempo`           | 3200                                                  | 分散トレーシングバックエンド                                                      |
| Grafana              | `grafana`         | 3001                                                  | Prometheus / Loki / Tempo を統合可視化                                            |
| Memcached            | `memcached`       | 11211                                                 | Tempo のキャッシュ                                                                |

### Langfuse の初期認証情報

| 項目       | 値                                             |
| ---------- | ---------------------------------------------- |
| UI URL     | [http://localhost:3000](http://localhost:3000) |
| ログイン   | `visitor@example.com` / `password`             |
| Public Key | `pk-123456789`                                 |
| Secret Key | `sk-123456789`                                 |

## 検証の仕方

`config/kong/` 以下に検証シナリオごとの宣言的設定ファイルが用意されています。`deck` CLI を使い、検証したいシナリオのファイルを適用します。

> [!TIP]
> 指定している`konnect-control-plane-name`, `konnect-token`は以下のように環境変数に設定しておくと、`deck`コマンドの実行時に省略することが可能です。
>
> ```sh
> export KONNECT_CONTROL_PLANE_NAME=<cp-name>
> export KONNECT_TOKEN=<your-konnect-token>
> ```

**例：**

```bash
deck gateway sync 
  --konnect-control-plane-name <cp-name> \
  --konnect-token <your-konnect-token> \
  config/kong/<scenario>.yaml
```

### シナリオの一覧

| ファイル                            | 検証内容                                             |
| ----------------------------------- | ---------------------------------------------------- |
| `01-semantic-routing.yaml`          | セマンティックルーティング                           |
| `02-least-connection.yaml`          | 最小コネクション数によるロードバランシング           |
| `03-lowest-latency.yaml`            | 最低レイテンシーによるロードバランシング             |
| `04-round-robin.yaml`               | ラウンドロビンによるロードバランシング               |
| `05-consistent-hashing.yaml`        | 一貫性ハッシュ（セッションアフィニティ）ルーティング |
| `06-lowest-usage.yaml`              | 最低使用量によるロードバランシング                   |
| `07-priority-routing.yaml`          | 優先度ベースのルーティング                           |
| `08-mcp-conversion-listener.yaml`   | MCP（Model Context Protocol）変換リスナー            |
| `09-mcp-passthrough-listener.yaml`  | MCP パススルーリスナー                               |
| `10-mcp-listener.yaml`              | MCP リスナー                                         |
| `11-mcp-with-acl.yaml`              | ACL 付き MCP                                         |
| `12-ai-rate-limiting-advanced.yaml` | トークンベースの AI レート制限                       |

また、確認方法や詳細な説明については、`docs/`以下のドキュメントを参照してください。
