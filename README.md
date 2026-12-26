# FlociCart – Serverless E-Commerce Platform

**A hands-on cloud engineering project demonstrating AWS serverless architecture, event-driven processing, infrastructure automation, and CI integration.**

[English](#english) | [日本語](#japanese)

---

# English

## 1. Project Overview

FlociCart is a cloud-native e-commerce application developed to explore and implement AWS services through a practical, end-to-end project.

The application demonstrates how multiple AWS services can work together to build a scalable, loosely coupled application using serverless computing, managed databases, asynchronous messaging, and automated infrastructure provisioning.

The entire environment can be provisioned and tested locally using **Floci**, an AWS-compatible local environment, without requiring an actual AWS account or incurring AWS infrastructure charges.

The project also includes a migration path for deploying the same application to real AWS infrastructure.

### Key Objectives

- Understand and implement AWS serverless architecture.
- Build RESTful APIs using Amazon API Gateway and AWS Lambda.
- Integrate multiple data stores according to their intended use cases.
- Implement asynchronous processing using Amazon SQS and SNS.
- Implement message retry handling and Dead Letter Queues (DLQ).
- Automate infrastructure provisioning through shell scripts.
- Configure IAM permissions and application-level AWS SDK clients.
- Implement integration testing and CI automation using GitHub Actions.
- Understand the differences between local AWS emulation and real AWS deployment.

## 2. Technology Stack

| Category | Technology | Purpose |
|---|---|---|
| Runtime | Node.js 20+ | Application runtime |
| Language | JavaScript (ES Modules) | Backend implementation |
| Cloud Platform | AWS | Cloud infrastructure |
| Local AWS Environment | Floci | Local AWS-compatible service emulation |
| API | Amazon API Gateway (HTTP API) | HTTP API endpoints |
| Serverless Compute | AWS Lambda | API and background processing |
| Object Storage | Amazon S3 | Static storefront hosting |
| CDN | Amazon CloudFront | Static content delivery |
| DNS | Amazon Route 53 | Domain name management |
| NoSQL Database | Amazon DynamoDB | Product catalog and order pipeline |
| Relational Database | Amazon RDS (PostgreSQL) | Order persistence |
| Caching | Amazon ElastiCache (Redis) | Product read-through caching |
| Messaging | Amazon SQS | Asynchronous message processing |
| Event Distribution | Amazon SNS | Event-driven message fan-out |
| Security | AWS IAM | Access control and permissions |
| Monitoring | Amazon CloudWatch | Application and Lambda logs |
| Tracing | AWS X-Ray | Distributed request tracing |
| Containerization | Docker / Docker Compose | Local environment management |
| Testing | Node.js test runner | Integration testing |
| CI/CD | GitHub Actions | Automated build and integration tests |
| AWS SDK | AWS SDK for JavaScript v3 | AWS service integration |

## 3. System Architecture

The application follows a serverless, event-driven architecture.

The storefront communicates with the backend through API Gateway. Lambda functions handle API requests, interact with the appropriate databases, and publish messages to asynchronous processing services.

The order-processing workflow uses SQS and SNS to distribute responsibilities across independent Lambda functions.

For a detailed architecture diagram and request lifecycle, see:

[`architecture.md`](architecture.md)

### Architecture Highlights

- Static storefront delivery through S3 and CloudFront.
- HTTP API endpoints through API Gateway.
- Four independent Lambda functions.
- DynamoDB for product catalog and order-processing status.
- PostgreSQL for persistent order data.
- Redis for product caching.
- SQS for asynchronous order processing.
- SNS for event distribution to multiple consumers.
- Dead Letter Queues for failed message handling.
- IAM-based permissions and X-Ray tracing.

## 4. Application Components

### 4.1 Frontend

The storefront is a static web application hosted on Amazon S3.

Its static assets include:

- `index.html`
- `app.js`
- `styles.css`
- `config.js`

The browser communicates with the backend using HTTP requests through API Gateway.

### 4.2 Backend API

The `flocicart-api` Lambda function handles application API requests.

Its responsibilities include:

- Product creation and retrieval.
- Product data access through Redis and DynamoDB.
- Order creation and retrieval.
- Persistent order storage in PostgreSQL.
- Enqueuing order-processing messages into SQS.
- Recording order-processing progress in DynamoDB.

The API is exposed through Amazon API Gateway (HTTP API).

### 4.3 Database Layer

The application uses different storage technologies according to their responsibilities.

| Database | Responsibility |
|---|---|
| DynamoDB – `flocicart-products` | Product catalog |
| DynamoDB – `flocicart-order-pipeline` | Per-order processing status |
| RDS PostgreSQL – `flocicart-pg` | Persistent order data |
| ElastiCache Redis – `flocicart-redis` | Product read-through cache |

This demonstrates the use of both relational and NoSQL databases, together with a caching layer.

### 4.4 Asynchronous Processing

Order processing is separated from the synchronous API request.

After an order is submitted:

1. The API stores the order in PostgreSQL.
2. A message is sent to the `orders-queue`.
3. The API returns a successful response without waiting for downstream processing.
4. The `orders-worker` Lambda consumes the message.
5. The worker publishes an `order.placed` event to SNS.
6. SNS distributes the event to two independent SQS queues.
7. The notification and analytics workers process their respective messages independently.

This design reduces coupling between application components and allows downstream tasks to run asynchronously.

### 4.5 Reliability and Failure Handling

The project implements:

- SQS-triggered Lambda processing.
- Automatic message retry handling.
- Dead Letter Queues after three failed attempts.
- Per-message failure reporting using `ReportBatchItemFailures`.
- Independent notification and analytics consumers.

These mechanisms help isolate processing failures and prevent a failed message from unnecessarily redelivering successfully processed messages in the same batch.

## 5. Order Processing Pipeline

The application includes an order-processing status endpoint:

`GET /orders/:orderId/pipeline`

The pipeline status is stored in the `flocicart-order-pipeline` DynamoDB table.

All four Lambda functions record their respective processing stages.

The storefront retrieves the actual processing status through the API and displays the progress.

The pipeline includes:

1. Database persistence.
2. Message queue submission.
3. Order worker processing.
4. SNS event publication.
5. Notification processing.
6. Analytics processing.

Each stage reflects the recorded processing result rather than relying on a predefined animation.

## 6. Project Structure

The project is organized into application code, Lambda functions, infrastructure scripts, configuration, and tests.

| Directory / File | Responsibility |
|---|---|
| `functions/` | Independent Lambda function implementations |
| `functions/ordersWorker/` | Asynchronous order processing |
| `functions/notificationsWorker/` | Notification event consumer |
| `functions/analyticsWorker/` | Analytics event consumer |
| `src/` | Application modules and shared logic |
| `src/config/` | Environment loading and AWS SDK configuration |
| `src/repositories/` | Database access and persistence logic |
| `workers/` | Optional standalone local worker |
| `scripts/` | Infrastructure setup and deployment automation |
| `scripts/lib/` | Shared shell utilities and environment configuration |
| `scripts/bootstrap/` | Infrastructure provisioning workflow |
| `scripts/lambda/` | Lambda deployment and configuration |
| `scripts/sqs/` | SQS queue configuration |
| `scripts/sns/` | SNS topic and subscription configuration |
| `scripts/s3/` | Static website hosting and upload |
| `scripts/route53/` | DNS configuration |
| `tests/` | Integration and smoke tests |
| `docs/` | Additional technical documentation |
| `.github/workflows/` | GitHub Actions workflow definitions |
| `.env.example` | Local environment configuration template |
| `.env.aws.example` | Real AWS configuration template |
| `docker-compose.yml` | Local Floci environment configuration |
| `package.json` | Dependencies and project commands |
| `architecture.md` | System architecture documentation |

## 7. Prerequisites

The following tools are required:

- Node.js 20 or later.
- Docker.
- Docker Compose.
- AWS CLI.
- `jq`.
- `zip`.
- `curl`.
- Git.

For the local environment, an actual AWS account is not required.

## 8. Running the Project Locally

The application can be provisioned entirely against Floci.

### Step 1: Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <YOUR_PROJECT_DIRECTORY>
```

### Step 2: Configure Environment Variables

Create the local environment configuration:

```bash
cp .env.example .env
```

The local environment uses the following AWS-compatible configuration:

```dotenv
AWS_ENDPOINT_URL=http://localhost:4566
AWS_DEFAULT_REGION=us-east-1
AWS_ACCESS_KEY_ID=test
AWS_SECRET_ACCESS_KEY=test
```

These credentials are local development placeholders, not real AWS credentials.

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Provision the Infrastructure

Run the automated bootstrap command:

```bash
npm run bootstrap
```

The bootstrap process starts the local Floci environment and provisions the required resources.

The automated setup includes:

- Docker Compose environment startup.
- IAM role configuration.
- DynamoDB table creation.
- RDS PostgreSQL provisioning.
- ElastiCache Redis provisioning.
- SQS queue and DLQ creation.
- SNS topic and subscriptions.
- S3 static website configuration.
- Lambda deployment.
- Lambda event source mappings.
- API Gateway HTTP API configuration.
- Storefront configuration and upload.

### Step 5: Access the Storefront

After bootstrap completes, open:

```text
http://localhost:4566/flocicart-web-000000000000/index.html
```

The local Floci account ID is `000000000000`, which is used in the S3 bucket name.

### Step 6: Verify the Application

Run the integration tests:

```bash
npm run test:integration
```

The smoke test suite verifies:

- Static website bucket availability.
- API connectivity.
- Product creation in DynamoDB.
- Product input validation.
- Product retrieval.
- Order persistence in PostgreSQL.
- Order message submission to SQS.
- Order retrieval.
- Unknown API route handling.

The test suite provides a basic automated verification of the provisioned application.

## 9. Infrastructure Automation

Infrastructure provisioning is automated through shell scripts.

The bootstrap process is designed to execute the infrastructure setup in a defined order and supports repeated execution through resource existence checks and idempotent operations.

The application uses a shared environment configuration to determine whether AWS CLI and SDK requests should target Floci or real AWS.

### Local Environment

When `AWS_ENDPOINT_URL` is configured:

- AWS CLI requests are directed to the local Floci endpoint.
- Local development credentials are used.
- AWS SDK clients use the local endpoint.
- Docker Compose starts the local environment.
- The local bootstrap workflow provisions the application.

### Real AWS Environment

When `AWS_ENDPOINT_URL` is not configured:

- AWS CLI requests use the regional AWS endpoints.
- AWS SDK clients use standard AWS configuration and credentials.
- Lambda functions use their execution roles.
- The bootstrap process provisions real AWS resources.
- Docker Compose startup for Floci is skipped.

The same application scripts support both environments without maintaining separate local and AWS implementations.

## 10. Continuous Integration

The project includes a GitHub Actions workflow:

`.github/workflows/flocicart-ci.yml`

The CI workflow performs:

1. Dependency installation using `npm ci`.
2. Local Floci environment startup.
3. Infrastructure bootstrap.
4. Integration smoke tests.

The CI workflow uses the local Floci endpoint and does not require AWS credentials or paid AWS infrastructure.

This allows the application infrastructure and core integration behavior to be verified automatically whenever the workflow runs.

## 11. Security Considerations

The project incorporates several AWS security practices:

- IAM role-based access for Lambda functions.
- Least-privilege permission configuration.
- Separation of local development credentials and real AWS credentials.
- No hardcoded real AWS credentials in the application.
- No static AWS credentials injected into deployed Lambda functions.
- Explicit confirmation required before deleting real AWS resources.

**Important:** Never commit `.env`, real AWS access keys, secret keys, session tokens, or other sensitive configuration to a public repository.

Before publishing the repository, verify that sensitive files are excluded through `.gitignore`.

## 12. Monitoring and Observability

The project integrates AWS monitoring and tracing services.

| Service | Implementation |
|---|---|
| CloudWatch Logs | Lambda execution and application logs |
| AWS X-Ray | Active tracing across the four Lambda functions |
| Order Pipeline | Per-stage processing status stored in DynamoDB |

These features provide visibility into application execution, background processing, and failure conditions.

## 13. Migrating to Real AWS

The project includes a migration path from Floci to real AWS infrastructure.

The same bootstrap scripts support both environments, but real AWS deployment requires additional configuration and careful consideration of resource costs.

### Prerequisites

- An AWS account.
- Properly configured AWS credentials.
- An appropriate AWS region.
- Required IAM permissions.
- Review of the infrastructure migration checklist.

### Configuration

Create the AWS environment file:

```bash
cp .env.aws.example .env
```

Configure the required AWS credentials and region:

```dotenv
AWS_ACCESS_KEY_ID=<YOUR_ACCESS_KEY>
AWS_SECRET_ACCESS_KEY=<YOUR_SECRET_KEY>
AWS_DEFAULT_REGION=us-east-1
```

Do not configure `AWS_ENDPOINT_URL` when targeting real AWS.

### Validate AWS Credentials

Run the read-only preflight check:

```bash
npm run preflight:aws
```

This verifies AWS authentication before infrastructure provisioning.

### Provision AWS Infrastructure

```bash
npm run bootstrap
```

The same bootstrap command provisions the application against real AWS instead of Floci.

### Important Cost Considerations

Real AWS deployment can incur charges, particularly for:

- Amazon RDS.
- Amazon ElastiCache.
- Amazon CloudFront.
- Amazon Route 53.
- Other provisioned AWS resources and data transfer.

Review the resource configuration and pricing before deploying.

**The project is validated locally against Floci; successful local execution should not be interpreted as proof of a production deployment to AWS.**

## 14. Cleanup

To remove locally provisioned resources:

```bash
npm run cleanup
npm run floci:down
```

When targeting real AWS, cleanup requires explicit confirmation:

```bash
CONFIRM_DELETE_REAL_AWS=yes npm run cleanup
```

Real AWS resource deletion may take additional time, particularly for RDS, ElastiCache, and CloudFront.

Always verify the target environment before running cleanup.

## 15. Learning Outcomes

Through implementing and testing this project, I gained practical experience with:

- AWS service integration using AWS SDK for JavaScript.
- Serverless application development with Lambda and API Gateway.
- Relational and NoSQL database integration.
- Redis caching strategies.
- Event-driven architecture using SQS and SNS.
- Asynchronous processing and message failure handling.
- Infrastructure automation using shell scripts.
- Docker-based local development environments.
- IAM configuration and permission management.
- Integration testing and GitHub Actions.
- Cloud monitoring and distributed tracing.
- Understanding the differences between local AWS emulation and real AWS deployment.

## 16. Project Scope

This project is a hands-on engineering and learning implementation.

The notification and analytics workers demonstrate independent event consumption and processing. They are not integrations with external production notification or analytics platforms.

The project focuses on demonstrating AWS infrastructure integration, application architecture, asynchronous processing, and automation rather than operating a production e-commerce business.

---

# Japanese

# FlociCart – サーバーレスECプラットフォーム

**AWSサーバーレスアーキテクチャ、イベント駆動型処理、インフラ構築の自動化、CI連携を実践するクラウドエンジニアリングプロジェクトです。**

## 1. プロジェクト概要

FlociCartは、AWSの各種サービスを実践的なアプリケーション開発を通じて理解・実装することを目的とした、クラウドネイティブなECアプリケーションです。

サーバーレスコンピューティング、マネージドデータベース、非同期メッセージング、インフラ構築の自動化など、複数のAWSサービスを連携させたアプリケーションアーキテクチャを実装しています。

AWS互換のローカル実行環境である**Floci**を利用することで、実際のAWSアカウントやAWSインフラの利用料金を必要とせず、ローカル環境でシステム全体の構築・動作確認が可能です。

また、同一のアプリケーションを実際のAWS環境へ移行するための仕組みも実装しています。

### 開発・検証の目的

- AWSサーバーレスアーキテクチャの理解と実装
- API GatewayとLambdaを利用したAPI開発
- 用途に応じた複数のデータストアの連携
- SQSとSNSを利用した非同期メッセージ処理
- メッセージのリトライ処理とDead Letter Queue（DLQ）の実装
- シェルスクリプトによるインフラ構築の自動化
- IAM権限管理とAWS SDKクライアントの設定
- GitHub Actionsを利用したCI・自動テスト
- AWSローカルエミュレーション環境と実AWS環境の違いの理解

## 2. 使用技術

| 分類 | 技術 | 用途 |
|---|---|---|
| 実行環境 | Node.js 20+ | アプリケーション実行環境 |
| 言語 | JavaScript (ES Modules) | バックエンド開発 |
| クラウド | AWS | クラウドインフラ |
| ローカル環境 | Floci | AWS互換ローカル実行環境 |
| API | Amazon API Gateway (HTTP API) | HTTP APIの提供 |
| サーバーレス | AWS Lambda | API・バックグラウンド処理 |
| オブジェクトストレージ | Amazon S3 | 静的Webサイトのホスティング |
| CDN | Amazon CloudFront | コンテンツ配信 |
| DNS | Amazon Route 53 | ドメイン管理 |
| NoSQL | Amazon DynamoDB | 商品情報・注文処理状況の管理 |
| RDB | Amazon RDS (PostgreSQL) | 注文データの永続化 |
| キャッシュ | Amazon ElastiCache (Redis) | 商品情報のキャッシュ |
| メッセージング | Amazon SQS | 非同期メッセージ処理 |
| イベント配信 | Amazon SNS | イベントのファンアウト |
| セキュリティ | AWS IAM | アクセス権限管理 |
| ログ管理 | Amazon CloudWatch | アプリケーションログ |
| トレーシング | AWS X-Ray | 分散トレーシング |
| コンテナ | Docker / Docker Compose | ローカル実行環境の構築 |
| テスト | Node.js Test Runner | 結合テスト |
| CI/CD | GitHub Actions | 自動テスト・CI |
| AWS SDK | AWS SDK for JavaScript v3 | AWSサービスとの連携 |

## 3. システムアーキテクチャ

本システムでは、サーバーレスアーキテクチャとイベント駆動型アーキテクチャを採用しています。

フロントエンドからAPI Gatewayを経由してバックエンドにアクセスし、LambdaがAPIリクエストの処理、データベース操作、非同期メッセージの送信を担当します。

注文処理ではSQSとSNSを利用し、複数のLambda関数に処理を分散することで、各コンポーネントの疎結合化を実現しています。

詳細な構成図およびリクエスト処理フローについては、以下を参照してください。

[`architecture.md`](architecture.md)

### アーキテクチャの主な特徴

- S3とCloudFrontによる静的コンテンツ配信
- API GatewayによるHTTP APIの提供
- 4つの独立したLambda関数
- DynamoDBによる商品情報・注文処理状況の管理
- PostgreSQLによる注文データの永続化
- Redisによる商品情報のキャッシュ
- SQSによる非同期メッセージ処理
- SNSによる複数コンシューマーへのイベント配信
- DLQによる失敗メッセージの管理
- IAMによるアクセス制御とX-Rayによるトレーシング

## 4. アプリケーション構成

### 4.1 フロントエンド

フロントエンドは静的Webアプリケーションとして実装し、Amazon S3に配置しています。

主な構成ファイル：

- `index.html`
- `app.js`
- `styles.css`
- `config.js`

ブラウザからHTTPリクエストを送信し、API Gateway経由でバックエンドと連携します。

### 4.2 バックエンドAPI

`flocicart-api` Lambda関数がアプリケーションのAPIリクエストを処理します。

主な処理：

- 商品情報の登録・取得
- RedisおよびDynamoDBを利用した商品データアクセス
- 注文情報の登録・取得
- PostgreSQLへの注文データ保存
- SQSへの注文処理メッセージ送信
- DynamoDBへの注文処理状況の記録

APIの公開にはAmazon API Gateway（HTTP API）を使用しています。

### 4.3 データベース構成

本システムでは、用途に応じて複数のデータストアを使い分けています。

| データベース | 役割 |
|---|---|
| DynamoDB – `flocicart-products` | 商品カタログ管理 |
| DynamoDB – `flocicart-order-pipeline` | 注文ごとの処理状況管理 |
| RDS PostgreSQL – `flocicart-pg` | 注文データの永続化 |
| ElastiCache Redis – `flocicart-redis` | 商品情報の読み取りキャッシュ |

RDBとNoSQLを組み合わせ、さらにキャッシュレイヤーを設ける構成を実装しています。

### 4.4 非同期注文処理

注文処理では、APIリクエストとバックグラウンド処理を分離しています。

注文が送信されると、以下の処理が実行されます。

1. APIが注文情報をPostgreSQLに保存します。
2. `orders-queue` に処理メッセージを送信します。
3. 後続処理の完了を待たずにAPIが成功レスポンスを返します。
4. `orders-worker` LambdaがSQSメッセージを取得します。
5. Workerが `order.placed` イベントをSNSに発行します。
6. SNSがイベントを2つの独立したSQSキューに配信します。
7. 通知処理と分析処理を、それぞれのLambda関数が独立して実行します。

この構成により、各処理の依存関係を減らし、非同期で独立した処理を実現しています。

### 4.5 信頼性・エラーハンドリング

以下の仕組みを実装しています。

- SQSイベントによるLambdaの起動
- メッセージの自動リトライ
- 3回の失敗後にDLQへメッセージを移動
- `ReportBatchItemFailures` によるメッセージ単位の失敗報告
- 通知処理と分析処理の独立した実行

これにより、一部のメッセージ処理が失敗した場合でも、正常に処理されたメッセージの不要な再処理を抑制できます。

## 5. 注文処理パイプライン

注文処理状況を取得するため、以下のAPIを実装しています。

`GET /orders/:orderId/pipeline`

処理状況はDynamoDBの `flocicart-order-pipeline` テーブルに保存されます。

4つのLambda関数がそれぞれの処理結果を記録し、フロントエンドはAPIを通じて実際の処理状況を取得・表示します。

主な処理ステージ：

1. データベースへの注文保存
2. メッセージキューへの登録
3. 注文Workerによる処理
4. SNSによるイベント配信
5. 通知処理
6. 分析処理

固定的なアニメーションではなく、DynamoDBに記録された実際の処理結果に基づいてステータスを表示します。

## 6. プロジェクト構成

本プロジェクトは、アプリケーションコード、Lambda関数、インフラ構築スクリプト、設定ファイル、テストコードで構成されています。

| ディレクトリ / ファイル | 役割 |
|---|---|
| `functions/` | Lambda関数の実装 |
| `functions/ordersWorker/` | 非同期注文処理 |
| `functions/notificationsWorker/` | 通知イベントの処理 |
| `functions/analyticsWorker/` | 分析イベントの処理 |
| `src/` | アプリケーション共通モジュール |
| `src/config/` | 環境変数・AWS SDK設定 |
| `src/repositories/` | データベースアクセス・永続化処理 |
| `workers/` | ローカル実行用の独立Worker |
| `scripts/` | インフラ構築・デプロイ自動化 |
| `scripts/lib/` | 共通シェル関数・環境設定 |
| `scripts/bootstrap/` | インフラ構築処理 |
| `scripts/lambda/` | Lambdaデプロイ・設定 |
| `scripts/sqs/` | SQSキュー設定 |
| `scripts/sns/` | SNSトピック・サブスクリプション設定 |
| `scripts/s3/` | 静的Webサイトの設定・アップロード |
| `scripts/route53/` | DNS設定 |
| `tests/` | 結合テスト・スモークテスト |
| `docs/` | 技術ドキュメント |
| `.github/workflows/` | GitHub Actions設定 |
| `.env.example` | ローカル環境設定テンプレート |
| `.env.aws.example` | 実AWS環境設定テンプレート |
| `docker-compose.yml` | ローカルFloci環境設定 |
| `package.json` | 依存パッケージ・実行コマンド |
| `architecture.md` | システムアーキテクチャ資料 |

## 7. 動作環境・前提条件

以下のツールが必要です。

- Node.js 20以上
- Docker
- Docker Compose
- AWS CLI
- `jq`
- `zip`
- `curl`
- Git

ローカル環境での実行には、実際のAWSアカウントは必要ありません。

## 8. ローカル環境での実行方法

Flociを利用して、ローカル環境にシステム全体を構築できます。

### Step 1：リポジトリの取得

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <YOUR_PROJECT_DIRECTORY>
```

### Step 2：環境変数の設定

ローカル環境用の設定ファイルを作成します。

```bash
cp .env.example .env
```

ローカル環境では、以下の設定を使用します。

```dotenv
AWS_ENDPOINT_URL=http://localhost:4566
AWS_DEFAULT_REGION=us-east-1
AWS_ACCESS_KEY_ID=test
AWS_SECRET_ACCESS_KEY=test
```

これらはローカル開発用のダミー認証情報であり、実際のAWS認証情報ではありません。

### Step 3：依存パッケージのインストール

```bash
npm install
```

### Step 4：インフラの構築

以下のコマンドを実行します。

```bash
npm run bootstrap
```

Bootstrap処理によってFlociのローカル環境が起動し、必要なAWSリソースが自動的に構築されます。

主な処理：

- Docker Composeによる環境起動
- IAMロール設定
- DynamoDBテーブル作成
- RDS PostgreSQL構築
- ElastiCache Redis構築
- SQSキューおよびDLQ作成
- SNSトピック・サブスクリプション設定
- S3静的Webサイト設定
- Lambdaデプロイ
- Lambdaイベントソースマッピング設定
- API Gateway HTTP API設定
- フロントエンド設定・アップロード

### Step 5：アプリケーションへのアクセス

Bootstrap完了後、以下のURLをブラウザで開きます。

```text
http://localhost:4566/flocicart-web-000000000000/index.html
```

FlociのローカルアカウントIDは `000000000000` であり、S3バケット名に使用されています。

### Step 6：動作確認

結合テストを実行します。

```bash
npm run test:integration
```

主な確認項目：

- 静的Webサイト用S3バケットの存在確認
- API接続確認
- DynamoDBへの商品登録
- 商品データの入力バリデーション
- 商品情報の取得
- PostgreSQLへの注文保存
- SQSへの注文メッセージ送信
- 注文情報の取得
- 存在しないAPIルートへの404レスポンス

## 9. インフラ構築の自動化

インフラ構築にはシェルスクリプトを使用しています。

Bootstrap処理は、定義された順序で各AWSリソースを構築する仕組みとなっており、リソースの存在確認や冪等性を考慮した処理によって、繰り返し実行できるようにしています。

また、共通の環境設定によって、AWS CLIおよびAWS SDKの接続先をFlociまたは実AWSに切り替えられます。

### ローカル環境

`AWS_ENDPOINT_URL` が設定されている場合：

- AWS CLIのリクエストはローカルFlociに送信されます。
- ローカル開発用の認証情報を使用します。
- AWS SDKクライアントはローカルエンドポイントを使用します。
- Docker Composeによってローカル環境を起動します。
- ローカル環境向けのBootstrap処理を実行します。

### 実AWS環境

`AWS_ENDPOINT_URL` が設定されていない場合：

- AWS CLIは通常のリージョナルエンドポイントを使用します。
- AWS SDKクライアントは標準のAWS認証情報と設定を使用します。
- Lambda関数は実行ロールを利用します。
- Bootstrap処理は実際のAWSリソースを構築します。
- Floci用のDocker Compose起動処理はスキップされます。

ローカル環境と実AWS環境で別々のスクリプトを管理することなく、同一のアプリケーションコードで両方に対応できる構成です。

## 10. CI（継続的インテグレーション）

GitHub ActionsによるCIワークフローを実装しています。

ワークフローファイル：

`.github/workflows/flocicart-ci.yml`

主な実行処理：

1. `npm ci` による依存パッケージのインストール
2. Flociローカル環境の起動
3. インフラのBootstrap
4. 結合テストの実行

CIではローカルFlociエンドポイントを使用するため、AWS認証情報や有料のAWSインフラを必要としません。

これにより、アプリケーションのインフラ構築と主要な連携処理を自動的に検証できます。

## 11. セキュリティ対策

本プロジェクトでは、以下のAWSセキュリティの考え方を取り入れています。

- Lambda関数に対するIAMロールベースのアクセス制御
- 最小権限の原則に基づくアクセス権限設定
- ローカル開発用認証情報と実AWS認証情報の分離
- 実際のAWS認証情報のハードコード防止
- デプロイされたLambda関数への固定認証情報の注入防止
- 実AWSリソースの削除時における明示的な確認処理

**注意：** `.env`、AWSアクセスキー、シークレットキー、セッショントークンなどの機密情報を公開リポジトリにコミットしないでください。

公開前に `.gitignore` の設定を確認してください。

## 12. 監視・可観測性

AWSの監視・トレーシングサービスを組み込んでいます。

| サービス | 実装内容 |
|---|---|
| CloudWatch Logs | Lambda実行ログ・アプリケーションログ |
| AWS X-Ray | 4つのLambda関数のActive Tracing |
| Order Pipeline | DynamoDBによる処理ステージごとの状況管理 |

これらの仕組みにより、アプリケーションの実行状況、バックグラウンド処理、エラー発生状況を確認できます。

## 13. 実AWS環境への移行

本プロジェクトでは、Flociから実AWS環境への移行を想定した構成を実装しています。

同一のBootstrapスクリプトを使用できますが、実AWS環境へのデプロイには追加設定とAWSリソースの利用料金に関する確認が必要です。

### 事前準備

- AWSアカウント
- 適切に設定されたAWS認証情報
- 利用するAWSリージョン
- 必要なIAM権限
- インフラ移行チェックリストの確認

### 設定

AWS用の環境設定ファイルを作成します。

```bash
cp .env.aws.example .env
```

AWS認証情報とリージョンを設定します。

```dotenv
AWS_ACCESS_KEY_ID=<YOUR_ACCESS_KEY>
AWS_SECRET_ACCESS_KEY=<YOUR_SECRET_KEY>
AWS_DEFAULT_REGION=us-east-1
```

実AWS環境では `AWS_ENDPOINT_URL` を設定しないでください。

### AWS認証確認

インフラ構築前に、以下の読み取り専用チェックを実行できます。

```bash
npm run preflight:aws
```

### AWSリソースの構築

```bash
npm run bootstrap
```

同じBootstrapコマンドによって、Flociではなく実際のAWS環境にリソースが構築されます。

### AWS利用料金に関する注意

実AWS環境では、以下のサービスを中心に利用料金が発生する可能性があります。

- Amazon RDS
- Amazon ElastiCache
- Amazon CloudFront
- Amazon Route 53
- その他のAWSリソースおよびデータ転送

デプロイ前にリソース構成と料金を確認してください。

**本プロジェクトで検証しているのはFlociを利用したローカル実行環境です。ローカルでの動作確認は、実AWS環境への本番デプロイ実績を意味するものではありません。**

## 14. リソースの削除

ローカル環境のリソースを削除する場合：

```bash
npm run cleanup
npm run floci:down
```

実AWS環境では、明示的な確認が必要です。

```bash
CONFIRM_DELETE_REAL_AWS=yes npm run cleanup
```

実AWS環境では、RDS、ElastiCache、CloudFrontなどの削除に時間がかかる場合があります。

削除コマンドを実行する前に、対象環境を必ず確認してください。

## 15. 習得した技術・スキル

本プロジェクトの実装および動作検証を通じて、以下の技術について実践的な経験を得ました。

- AWS SDK for JavaScriptを利用したAWSサービス連携
- LambdaとAPI Gatewayによるサーバーレスアプリケーション開発
- RDB・NoSQLデータベースの連携
- Redisを利用したキャッシュ戦略
- SQS・SNSを利用したイベント駆動型アーキテクチャ
- 非同期処理とメッセージ障害対応
- シェルスクリプトによるインフラ構築の自動化
- Dockerを利用したローカル開発環境の構築
- IAMによる権限管理
- GitHub ActionsによるCI・自動テスト
- CloudWatchとX-Rayによる監視・トレーシング
- AWSローカルエミュレーション環境と実AWS環境の違いの理解

## 16. プロジェクトの範囲

本プロジェクトは、AWSの各種サービスの連携、アプリケーションアーキテクチャ、非同期処理、インフラ自動化について理解を深めるための実践的な開発・検証プロジェクトです。

通知処理および分析処理のWorkerは、独立したイベント受信・処理を実証するための実装であり、外部の本番通知サービスや分析プラットフォームとの連携は含まれていません。

実際のEC事業の運用ではなく、AWSインフラとアプリケーションの連携技術を実践的に理解・検証することを主な目的としています。