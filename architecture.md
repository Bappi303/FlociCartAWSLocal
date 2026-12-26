# FlociCart – System Architecture

**Serverless E-Commerce Platform | AWS Cloud Architecture | Event-Driven Processing**

[English](#english) | [日本語](#japanese)

---

# English

## 1. Architecture Overview

FlociCart follows a serverless and event-driven architecture built around AWS managed services.

The system separates frontend delivery, API processing, data persistence, and asynchronous background processing into independent components.

The architecture consists of the following layers:

1. **Client Layer** – Browser-based e-commerce storefront.
2. **Edge and Delivery Layer** – DNS, CDN, and static content hosting.
3. **API Layer** – HTTP API entry point.
4. **Compute Layer** – Lambda functions for API and background processing.
5. **Data Layer** – Relational database, NoSQL database, and caching.
6. **Messaging Layer** – SQS and SNS for asynchronous communication.
7. **Security and Observability Layer** – IAM, CloudWatch, and X-Ray.

## 2. Architecture Diagram

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "nodeSpacing": 30, "rankSpacing": 80, "padding": 15, "curve": "basis"}, "themeVariables": {"fontSize": "20px"}}}%%

flowchart TB
    classDef client fill:#232F3E,stroke:#FF9900,color:#fff,stroke-width:2px;
    classDef network fill:#8C4FFF,stroke:#232F3E,color:#fff,stroke-width:2px;
    classDef compute fill:#ED7100,stroke:#232F3E,color:#fff,stroke-width:2px;
    classDef storage fill:#7AA116,stroke:#232F3E,color:#fff,stroke-width:2px;
    classDef database fill:#527FFF,stroke:#232F3E,color:#fff,stroke-width:2px;
    classDef integration fill:#E7A800,stroke:#232F3E,color:#111,stroke-width:2px;
    classDef security fill:#DD344C,stroke:#232F3E,color:#fff,stroke-width:2px;

    Browser["Browser<br/>FlociCart Storefront"]:::client

    subgraph EDGE["Edge & Delivery"]
        direction TB
        R53["Route 53<br/>DNS"]:::network
        CF["CloudFront<br/>CDN Distribution"]:::network
        S3["S3<br/>Static Website Hosting"]:::storage
    end

    subgraph API["API Layer"]
        APIGW["API Gateway<br/>HTTP API"]:::network
    end

    subgraph COMPUTE["Compute Layer - Four Lambda Functions"]
        direction TB
        ApiFn["Lambda<br/>flocicart-api"]:::compute
        WorkerFn["Lambda<br/>orders-worker"]:::compute
        NotifFn["Lambda<br/>notifications-worker"]:::compute
        AnalyticsFn["Lambda<br/>analytics-worker"]:::compute
    end

    subgraph DATA["Data Layer"]
        direction TB
        DdbCatalog[("DynamoDB<br/>flocicart-products")]:::database
        Redis[("ElastiCache Redis<br/>Product Cache")]:::database
        Rds[("RDS PostgreSQL<br/>Order Storage")]:::database
        DdbPipeline[("DynamoDB<br/>flocicart-order-pipeline")]:::database
    end

    subgraph ASYNC["Messaging & Event Integration"]
        direction TB
        SqsOrders["SQS<br/>orders-queue"]:::integration
        SqsDlq["SQS<br/>orders-queue-dlq"]:::integration
        SnsTopic{{"SNS<br/>order-events"}}:::integration
        SqsNotif["SQS<br/>order-events-notifications"]:::integration
        SqsAnalytics["SQS<br/>order-events-analytics"]:::integration
    end

    subgraph SEC["Security & Observability"]
        direction TB
        Role["IAM Role<br/>flocicart-app-role"]:::security
        Xray["AWS X-Ray<br/>Active Tracing"]:::security
        Logs["CloudWatch Logs"]:::security
    end

    Browser -->|HTTPS| R53 --> CF
    CF -->|Static Assets| S3

    Browser -->|HTTP Requests| APIGW
    APIGW --> ApiFn

    ApiFn -->|Read-through Cache| Redis
    Redis -.->|Cache Miss| DdbCatalog
    ApiFn --> DdbCatalog
    ApiFn -->|Order CRUD| Rds

    ApiFn -->|Enqueue Order| SqsOrders
    ApiFn -->|Record DB and Queue Stages| DdbPipeline
    Browser -.->|GET /orders/:id/pipeline| APIGW

    SqsOrders --> WorkerFn
    SqsOrders -.->|After 3 Failed Attempts| SqsDlq

    WorkerFn -->|Record Worker Stage| DdbPipeline
    WorkerFn -->|Publish order.placed| SnsTopic
    WorkerFn -->|Record Fan-out Stage| DdbPipeline

    SnsTopic --> SqsNotif
    SnsTopic --> SqsAnalytics

    SqsNotif --> NotifFn
    SqsAnalytics --> AnalyticsFn

    NotifFn -->|Record Notification Stage| DdbPipeline
    AnalyticsFn -->|Record Analytics Stage| DdbPipeline

    ApiFn -.->|Assumes| Role
    WorkerFn -.->|Assumes| Role
    NotifFn -.->|Assumes| Role
    AnalyticsFn -.->|Assumes| Role

    Role -.-> Xray
    Role -.-> Logs
```

### Architecture Color Legend

| Color | Category | Services |
|---|---|---|
| 🟧 Orange | Compute | AWS Lambda |
| 🟩 Green | Storage | Amazon S3 |
| 🟦 Blue | Database | DynamoDB, RDS, Redis |
| 🟪 Purple | Networking / Content Delivery | Route 53, CloudFront, API Gateway |
| 🟥 Red | Security / Observability | IAM, X-Ray, CloudWatch |
| 🟨 Yellow | Application Integration | SQS, SNS |
| ⬛ Dark | Client | Web Browser |

## 3. Request Lifecycle

### 3.1 Static Storefront Delivery

**Flow:**

Browser → Route 53 → CloudFront → S3

The storefront is hosted as static content in Amazon S3.

Route 53 provides DNS resolution, while CloudFront acts as the CDN distribution layer for delivering static assets.

The browser loads the storefront independently of the dynamic API processing path.

### 3.2 Synchronous API Request

**Flow:**

Browser → API Gateway → `flocicart-api` → Database

The browser sends HTTP requests to API Gateway, which invokes the main Lambda function.

Examples include:

- `GET /products`
- `POST /products`
- `GET /orders`
- `POST /orders`

The API Lambda handles the request and communicates with the appropriate data store.

Product requests use DynamoDB with Redis caching, while order operations use PostgreSQL.

The API returns a response to the browser after the synchronous operations are completed.

The response also includes timing metadata, and product reads indicate whether the cache was used.

### 3.3 Order Creation

**Flow:**

Browser → API Gateway → Lambda → PostgreSQL + SQS

When a customer submits an order:

1. API Gateway invokes the main API Lambda.
2. The Lambda persists the order in PostgreSQL.
3. The Lambda sends an order-processing message to SQS.
4. The order pipeline status is recorded in DynamoDB.
5. The API returns an HTTP `201` response.

The API does not wait for the downstream background processing to finish.

This separates customer-facing request processing from asynchronous operations.

### 3.4 Asynchronous Order Processing

**Flow:**

SQS → orders-worker → SNS → Multiple SQS Queues → Independent Lambda Workers

After the order message enters SQS, the `orders-worker` Lambda consumes it through an event source mapping.

The worker:

1. Retrieves the order message.
2. Processes the order event.
3. Publishes an `order.placed` event to SNS.
4. Records the processing status in DynamoDB.

SNS distributes the event to two independent SQS queues:

- `order-events-notifications`
- `order-events-analytics`

Each queue invokes its own Lambda function.

The notification and analytics workers process the event independently.

This architecture demonstrates event-driven fan-out, where one published event can trigger multiple independent consumers.

### 3.5 Message Failure Handling

The order-processing queue has a Dead Letter Queue:

`orders-queue-dlq`

Messages that repeatedly fail processing are moved to the DLQ after three unsuccessful attempts.

The Lambda event source mappings use `ReportBatchItemFailures` to report individual message failures.

This helps prevent successfully processed messages from being unnecessarily retried when another message in the same batch fails.

### 3.6 Order Pipeline Monitoring

**API Endpoint:**

`GET /orders/:orderId/pipeline`

The application provides a real-time processing-status view through the storefront.

The API retrieves processing records from the `flocicart-order-pipeline` DynamoDB table.

Each Lambda function records its own processing stage.

The storefront displays the recorded result for each stage, including success or failure information.

This makes it possible to observe the actual progress of an order across multiple independent services.

## 4. AWS Services and Responsibilities

| Service | Category | Responsibility |
|---|---|---|
| Amazon Route 53 | Networking | DNS management for the CloudFront distribution |
| Amazon CloudFront | Networking | CDN delivery of static storefront content |
| Amazon S3 | Storage | Static website hosting |
| Amazon API Gateway | Networking | HTTP API entry point |
| AWS Lambda | Compute | API handling and asynchronous background processing |
| Amazon DynamoDB | Database | Product catalog and order pipeline tracking |
| Amazon RDS PostgreSQL | Database | Persistent order storage |
| Amazon ElastiCache Redis | Database | Product read-through caching |
| Amazon SQS | Application Integration | Asynchronous processing and message delivery |
| Amazon SNS | Application Integration | Event distribution to multiple subscribers |
| AWS IAM | Security | Role-based permissions and service access |
| Amazon CloudWatch Logs | Observability | Lambda and application logging |
| AWS X-Ray | Observability | Active tracing across Lambda functions |

### Lambda Function Responsibilities

| Lambda Function | Trigger | Responsibility |
|---|---|---|
| `flocicart-api` | API Gateway | Product and order API operations |
| `orders-worker` | SQS | Order processing and SNS event publishing |
| `notifications-worker` | SQS | Notification event consumption |
| `analytics-worker` | SQS | Analytics event consumption |

All four Lambda functions use the shared IAM role:

`flocicart-app-role`

X-Ray active tracing is enabled across the four functions.

## 5. Database and Caching Architecture

The application uses multiple storage technologies to demonstrate different data access patterns.

### DynamoDB – Product Catalog

Table:

`flocicart-products`

Responsibilities:

- Store product catalog information.
- Support product creation and retrieval.
- Serve as the persistent data source for product information.

### DynamoDB – Order Pipeline

Table:

`flocicart-order-pipeline`

Responsibilities:

- Store order-processing status.
- Track individual processing stages.
- Record results from multiple Lambda functions.
- Provide pipeline information to the API.

### RDS PostgreSQL – Order Storage

Instance:

`flocicart-pg`

Responsibilities:

- Store persistent order records.
- Handle order creation and retrieval.
- Provide relational data storage for order operations.

### ElastiCache Redis – Product Cache

Instance:

`flocicart-redis`

The application uses a read-through caching approach for product data.

When product information is requested:

1. The application checks Redis.
2. If the data is available, it is returned from the cache.
3. If the data is not available, DynamoDB is accessed.
4. The retrieved data can then be used to populate the cache.

This reduces repeated database reads when cached product data is available.

## 6. Messaging Architecture

The messaging layer uses SQS and SNS together.

### SQS – Order Queue

Queue:

`orders-queue`

Purpose:

- Receive order-processing messages from the API.
- Trigger the order worker Lambda.
- Decouple order creation from background processing.

### SNS – Order Events

Topic:

`order-events`

Purpose:

- Receive published order events.
- Distribute events to multiple independent subscribers.

### SQS – Downstream Queues

| Queue | Consumer |
|---|---|
| `order-events-notifications` | `notifications-worker` |
| `order-events-analytics` | `analytics-worker` |

SNS subscription-based fan-out allows each downstream consumer to process the same event independently.

### Dead Letter Queue

Queue:

`orders-queue-dlq`

Purpose:

- Capture messages that repeatedly fail processing.
- Prevent indefinite retry cycles.
- Provide a place to investigate failed messages.

## 7. Security and Observability

### IAM

The application uses a shared IAM role:

`flocicart-app-role`

The role provides the required AWS permissions to the Lambda functions.

Permissions are configured based on the services used by the application, following the principle of least privilege.

### CloudWatch Logs

Lambda execution logs are available through Amazon CloudWatch Logs.

These logs help investigate:

- API execution errors.
- Lambda processing failures.
- Background worker execution.
- Application-level errors.

### AWS X-Ray

Active tracing is enabled for all four Lambda functions.

X-Ray helps observe application execution across the serverless components.

## 8. Local and Real AWS Architecture

The application supports two execution environments.

| Component | Local Environment (Floci) | Real AWS |
|---|---|---|
| AWS API Endpoint | `http://localhost:4566` | Regional AWS endpoints |
| Credentials | Local placeholder credentials | AWS credentials / execution roles |
| AWS SDK | Local endpoint configuration | Standard AWS SDK configuration |
| Infrastructure | Locally provisioned resources | Actual AWS resources |
| Compute | Locally emulated Lambda | AWS Lambda |
| Databases | Locally emulated services | Managed AWS databases |
| Messaging | Locally emulated SQS/SNS | Amazon SQS/SNS |
| Infrastructure Startup | Docker Compose | AWS resource provisioning |
| Cleanup | Local resource deletion | Explicit deletion confirmation |

The environment is controlled through:

`AWS_ENDPOINT_URL`

When this variable is configured, the application targets Floci.

When it is absent, the application uses the normal AWS service endpoints and credentials.

This approach allows the same infrastructure scripts and application code to support both environments.

**Note:** Local execution against Floci does not guarantee that every service behavior is identical to real AWS. AWS-specific permissions, networking, deployment requirements, and service limitations should be validated separately before an actual deployment.

---

# Japanese

# FlociCart – システムアーキテクチャ

**サーバーレスECプラットフォーム | AWSクラウドアーキテクチャ | イベント駆動型処理**

## 1. アーキテクチャ概要

FlociCartは、AWSのマネージドサービスを中心に構成したサーバーレス・イベント駆動型アーキテクチャを採用しています。

フロントエンドの配信、API処理、データ永続化、非同期バックグラウンド処理をそれぞれ独立したコンポーネントとして構成しています。

システムは以下の7つのレイヤーで構成されています。

1. **クライアント層** – ブラウザ上で動作するECストアフロント
2. **エッジ・配信層** – DNS、CDN、静的コンテンツのホスティング
3. **API層** – HTTP APIのエントリーポイント
4. **コンピューティング層** – API処理およびバックグラウンド処理を担当するLambda
5. **データ層** – RDB、NoSQL、キャッシュ
6. **メッセージング層** – 非同期通信を実現するSQS・SNS
7. **セキュリティ・可観測性層** – IAM、CloudWatch、X-Ray

## 2. システム構成図

```mermaid
%%{init: {"flowchart": {"useMaxWidth": true, "nodeSpacing": 30, "rankSpacing": 80, "padding": 15, "curve": "basis"}, "themeVariables": {"fontSize": "20px"}}}%%

flowchart TB
    classDef client fill:#232F3E,stroke:#FF9900,color:#fff,stroke-width:2px;
    classDef network fill:#8C4FFF,stroke:#232F3E,color:#fff,stroke-width:2px;
    classDef compute fill:#ED7100,stroke:#232F3E,color:#fff,stroke-width:2px;
    classDef storage fill:#7AA116,stroke:#232F3E,color:#fff,stroke-width:2px;
    classDef database fill:#527FFF,stroke:#232F3E,color:#fff,stroke-width:2px;
    classDef integration fill:#E7A800,stroke:#232F3E,color:#111,stroke-width:2px;
    classDef security fill:#DD344C,stroke:#232F3E,color:#fff,stroke-width:2px;

    Browser["ブラウザ<br/>FlociCart Storefront"]:::client

    subgraph EDGE["エッジ・配信層"]
        direction TB
        R53["Route 53<br/>DNS"]:::network
        CF["CloudFront<br/>CDN"]:::network
        S3["S3<br/>静的Webサイト"]:::storage
    end

    subgraph API["API層"]
        APIGW["API Gateway<br/>HTTP API"]:::network
    end

    subgraph COMPUTE["コンピューティング層 - 4つのLambda関数"]
        direction TB
        ApiFn["Lambda<br/>flocicart-api"]:::compute
        WorkerFn["Lambda<br/>orders-worker"]:::compute
        NotifFn["Lambda<br/>notifications-worker"]:::compute
        AnalyticsFn["Lambda<br/>analytics-worker"]:::compute
    end

    subgraph DATA["データ層"]
        direction TB
        DdbCatalog[("DynamoDB<br/>flocicart-products")]:::database
        Redis[("ElastiCache Redis<br/>商品キャッシュ")]:::database
        Rds[("RDS PostgreSQL<br/>注文データ")]:::database
        DdbPipeline[("DynamoDB<br/>flocicart-order-pipeline")]:::database
    end

    subgraph ASYNC["メッセージング・イベント連携層"]
        direction TB
        SqsOrders["SQS<br/>orders-queue"]:::integration
        SqsDlq["SQS<br/>orders-queue-dlq"]:::integration
        SnsTopic{{"SNS<br/>order-events"}}:::integration
        SqsNotif["SQS<br/>order-events-notifications"]:::integration
        SqsAnalytics["SQS<br/>order-events-analytics"]:::integration
    end

    subgraph SEC["セキュリティ・可観測性"]
        direction TB
        Role["IAM Role<br/>flocicart-app-role"]:::security
        Xray["AWS X-Ray<br/>Active Tracing"]:::security
        Logs["CloudWatch Logs"]:::security
    end

    Browser -->|HTTPS| R53 --> CF
    CF -->|静的コンテンツ| S3

    Browser -->|HTTPリクエスト| APIGW
    APIGW --> ApiFn

    ApiFn -->|Read-through Cache| Redis
    Redis -.->|Cache Miss| DdbCatalog
    ApiFn --> DdbCatalog
    ApiFn -->|注文データ操作| Rds

    ApiFn -->|注文メッセージ送信| SqsOrders
    ApiFn -->|DB・Queue状態記録| DdbPipeline
    Browser -.->|GET /orders/:id/pipeline| APIGW

    SqsOrders --> WorkerFn
    SqsOrders -.->|3回失敗後| SqsDlq

    WorkerFn -->|Worker状態記録| DdbPipeline
    WorkerFn -->|order.placed発行| SnsTopic
    WorkerFn -->|Fan-out状態記録| DdbPipeline

    SnsTopic --> SqsNotif
    SnsTopic --> SqsAnalytics

    SqsNotif --> NotifFn
    SqsAnalytics --> AnalyticsFn

    NotifFn -->|通知処理状態記録| DdbPipeline
    AnalyticsFn -->|分析処理状態記録| DdbPipeline

    ApiFn -.->|IAMロール利用| Role
    WorkerFn -.->|IAMロール利用| Role
    NotifFn -.->|IAMロール利用| Role
    AnalyticsFn -.->|IAMロール利用| Role

    Role -.-> Xray
    Role -.-> Logs
```

### アーキテクチャの色分け

| 色 | 分類 | 対象サービス |
|---|---|---|
| 🟧 オレンジ | コンピューティング | AWS Lambda |
| 🟩 グリーン | ストレージ | Amazon S3 |
| 🟦 ブルー | データベース | DynamoDB、RDS、Redis |
| 🟪 パープル | ネットワーク・コンテンツ配信 | Route 53、CloudFront、API Gateway |
| 🟥 レッド | セキュリティ・可観測性 | IAM、X-Ray、CloudWatch |
| 🟨 イエロー | アプリケーション連携 | SQS、SNS |
| ⬛ ダーク | クライアント | Webブラウザ |

## 3. リクエスト処理フロー

### 3.1 静的Webサイトの配信

**処理フロー：**

Browser → Route 53 → CloudFront → S3

フロントエンドは静的WebコンテンツとしてAmazon S3に配置しています。

Route 53がDNS名前解決を担当し、CloudFrontがCDNとして静的コンテンツを配信します。

ブラウザは動的なAPI処理とは独立して、フロントエンドのコンテンツを取得します。

### 3.2 同期APIリクエスト

**処理フロー：**

Browser → API Gateway → `flocicart-api` → Database

ブラウザから送信されたHTTPリクエストはAPI Gatewayを経由し、メインのLambda関数によって処理されます。

主なAPI：

- `GET /products`
- `POST /products`
- `GET /orders`
- `POST /orders`

Lambdaはリクエスト内容に応じて、適切なデータストアと連携します。

商品情報にはRedisとDynamoDBを利用し、注文情報にはPostgreSQLを利用します。

同期処理が完了すると、APIはブラウザにレスポンスを返します。

レスポンスには処理時間に関するメタデータも含まれ、商品取得時にはキャッシュの利用状況も確認できます。

### 3.3 注文登録処理

**処理フロー：**

Browser → API Gateway → Lambda → PostgreSQL + SQS

顧客が注文を送信すると、以下の処理が実行されます。

1. API GatewayがメインのAPI Lambdaを呼び出します。
2. Lambdaが注文データをPostgreSQLに保存します。
3. Lambdaが注文処理メッセージをSQSに送信します。
4. DynamoDBに注文処理状況を記録します。
5. APIがHTTP `201` レスポンスを返します。

この時点で、後続のバックグラウンド処理の完了を待つ必要はありません。

これにより、顧客向けのAPI処理と非同期バックグラウンド処理を分離しています。

### 3.4 非同期注文処理

**処理フロー：**

SQS → orders-worker → SNS → 複数のSQSキュー → 独立したLambda Worker

注文メッセージがSQSに登録されると、イベントソースマッピングを通じて `orders-worker` Lambdaが起動します。

Workerの主な処理：

1. 注文メッセージの取得
2. 注文イベントの処理
3. SNSへの `order.placed` イベント発行
4. DynamoDBへの処理状況の記録

SNSはイベントを以下の2つの独立したSQSキューに配信します。

- `order-events-notifications`
- `order-events-analytics`

それぞれのキューが対応するLambda関数を起動します。

通知処理と分析処理は独立して実行されます。

この構成により、1つのイベントを複数の独立したコンシューマーに配信するイベント駆動型のFan-out処理を実現しています。

### 3.5 メッセージ障害対応

注文処理キューにはDead Letter Queueを設定しています。

対象キュー：

`orders-queue-dlq`

メッセージ処理が3回連続で失敗した場合、対象メッセージはDLQに移動します。

また、Lambdaのイベントソースマッピングでは `ReportBatchItemFailures` を利用し、メッセージ単位で失敗を報告します。

これにより、同一バッチ内の一部メッセージが失敗した場合でも、正常に処理されたメッセージの不要な再処理を抑制できます。

### 3.6 注文処理状況の監視

**APIエンドポイント：**

`GET /orders/:orderId/pipeline`

フロントエンドでは、注文処理の進捗状況を確認できます。

APIはDynamoDBの `flocicart-order-pipeline` テーブルから処理状況を取得します。

各Lambda関数は、自身が担当する処理ステージの結果を記録します。

フロントエンドは、各ステージの実際の処理結果を取得して、成功・失敗などの状態を表示します。

これにより、複数の独立したAWSサービスを経由する注文処理の進捗を可視化できます。

## 4. AWSサービスと役割

| サービス | 分類 | 役割 |
|---|---|---|
| Amazon Route 53 | ネットワーク | CloudFront向けのDNS管理 |
| Amazon CloudFront | ネットワーク | 静的コンテンツのCDN配信 |
| Amazon S3 | ストレージ | 静的Webサイトのホスティング |
| Amazon API Gateway | ネットワーク | HTTP APIのエントリーポイント |
| AWS Lambda | コンピューティング | API処理・非同期バックグラウンド処理 |
| Amazon DynamoDB | データベース | 商品カタログ・注文処理状況の管理 |
| Amazon RDS PostgreSQL | データベース | 注文データの永続化 |
| Amazon ElastiCache Redis | データベース | 商品情報の読み取りキャッシュ |
| Amazon SQS | アプリケーション連携 | 非同期処理・メッセージ配信 |
| Amazon SNS | アプリケーション連携 | 複数の購読先へのイベント配信 |
| AWS IAM | セキュリティ | ロールベースのアクセス制御 |
| Amazon CloudWatch Logs | 可観測性 | Lambda・アプリケーションログ |
| AWS X-Ray | 可観測性 | Lambda関数間のトレーシング |

### Lambda関数の役割

| Lambda関数 | 起動元 | 主な役割 |
|---|---|---|
| `flocicart-api` | API Gateway | 商品・注文API処理 |
| `orders-worker` | SQS | 注文処理・SNSイベント発行 |
| `notifications-worker` | SQS | 通知イベントの受信・処理 |
| `analytics-worker` | SQS | 分析イベントの受信・処理 |

4つのLambda関数は、共通のIAMロールを利用します。

`flocicart-app-role`

また、4つすべてのLambda関数でX-RayのActive Tracingを有効にしています。

## 5. データベース・キャッシュ構成

本アプリケーションでは、用途に応じて複数のデータストアを使い分けています。

### DynamoDB – 商品カタログ

テーブル名：

`flocicart-products`

主な役割：

- 商品カタログ情報の保存
- 商品情報の登録・取得
- 商品データの永続的な保存先

### DynamoDB – 注文処理状況

テーブル名：

`flocicart-order-pipeline`

主な役割：

- 注文ごとの処理状況の保存
- 各処理ステージの追跡
- 複数のLambda関数からの処理結果の記録
- APIへの処理状況の提供

### RDS PostgreSQL – 注文データ

インスタンス名：

`flocicart-pg`

主な役割：

- 注文レコードの永続化
- 注文情報の登録・取得
- 注文データのリレーショナル管理

### ElastiCache Redis – 商品キャッシュ

インスタンス名：

`flocicart-redis`

商品データの取得にはRead-through Cache方式を採用しています。

商品情報の取得時：

1. Redisにキャッシュが存在するか確認します。
2. キャッシュが存在する場合はRedisからデータを取得します。
3. キャッシュが存在しない場合はDynamoDBにアクセスします。
4. 取得したデータをキャッシュに反映することができます。

これにより、キャッシュが利用できる場合、DynamoDBへの繰り返しアクセスを削減できます。

## 6. メッセージングアーキテクチャ

メッセージング層では、SQSとSNSを組み合わせて利用しています。

### SQS – 注文キュー

キュー名：

`orders-queue`

主な役割：

- APIからの注文処理メッセージの受信
- 注文Worker Lambdaの起動
- 注文登録処理とバックグラウンド処理の分離

### SNS – 注文イベント

トピック名：

`order-events`

主な役割：

- 発行された注文イベントの受信
- 複数の独立した購読先へのイベント配信

### SQS – 後続処理キュー

| キュー名 | コンシューマー |
|---|---|
| `order-events-notifications` | `notifications-worker` |
| `order-events-analytics` | `analytics-worker` |

SNSのサブスクリプションによるFan-out構成を利用し、同一イベントを複数の後続処理に独立して配信します。

### Dead Letter Queue

キュー名：

`orders-queue-dlq`

主な役割：

- 繰り返し失敗するメッセージの隔離
- 無限リトライの防止
- 失敗メッセージの調査・確認

## 7. セキュリティ・可観測性

### IAM

共通IAMロール：

`flocicart-app-role`

各Lambda関数が必要なAWSサービスにアクセスできるようにIAMロールを設定しています。

最小権限の原則に基づき、アプリケーションで利用するサービスに応じたアクセス権限を設定しています。

### CloudWatch Logs

Amazon CloudWatch LogsでLambdaの実行ログを管理しています。

主な調査対象：

- API実行時のエラー
- Lambda処理の失敗
- バックグラウンドWorkerの実行状況
- アプリケーション内部のエラー

### AWS X-Ray

4つすべてのLambda関数でActive Tracingを有効にしています。

サーバーレスコンポーネント間の処理状況をトレースし、アプリケーションの実行状況を把握するために利用します。

## 8. ローカル環境と実AWS環境の違い

本アプリケーションは、2つの実行環境に対応しています。

| 項目 | ローカル環境（Floci） | 実AWS環境 |
|---|---|---|
| AWS API接続先 | `http://localhost:4566` | AWSリージョナルエンドポイント |
| 認証情報 | ローカル用ダミー認証情報 | AWS認証情報・実行ロール |
| AWS SDK | ローカルエンドポイント設定 | 標準AWS SDK設定 |
| インフラ | ローカル環境に構築 | 実際のAWSリソース |
| コンピューティング | ローカルエミュレーション | AWS Lambda |
| データベース | ローカルエミュレーション | AWSマネージドDB |
| メッセージング | ローカルエミュレーション | Amazon SQS / SNS |
| インフラ起動 | Docker Compose | AWSリソース構築 |
| リソース削除 | ローカルリソース削除 | 明示的な削除確認が必要 |

実行環境の切り替えは、以下の環境変数によって制御します。

`AWS_ENDPOINT_URL`

この変数が設定されている場合、アプリケーションはFlociを接続先として利用します。

設定されていない場合は、通常のAWSサービスエンドポイントと認証情報を利用します。

この仕組みにより、ローカル環境と実AWS環境で同じインフラ構築スクリプトおよびアプリケーションコードを利用できます。

**注意：** Flociによるローカル実行環境と実AWS環境では、すべてのサービス動作が完全に一致するとは限りません。実AWSへのデプロイ前には、AWS固有の権限設定、ネットワーク構成、デプロイ要件、サービスの制約を別途確認・検証する必要があります。