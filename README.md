# 🛰️ AWS News Summarizer

AWS の新着情報（What's New）を毎朝自動で取得し、**まだ送っていない記事だけ**を Amazon Bedrock で**日本語に要約**して、Slack に1通にまとめて届けるサーバーレスシステムです。インフラはすべて Terraform で管理しています。

> **目的**：大量に出る AWS のアップデートを、毎朝1回、日本語の短い要約で受け取る。
> 見逃さず、追いかけすぎない。

Slack に届くメッセージの例（2026年12月12日の実際の配信から抜粋）：

```
AWS新着情報（11件）

• Amazon S3 Vectors now supports server access logging
  Amazon S3 Vectorsがサーバーアクセスログ機能に対応し、ベクトルバケットへのリクエストを詳細に記録できるようになりました。
  セキュリティ監査やアクセス分析、コスト配分が容易になり、既存のログ分析ワークフローをそのまま活用できるため、
  S3 Vectorsを利用するユーザーの運用効率が向上します。

• （…要約付きで最大10件…）

ほかの新着（1件、要約なし）
• AWS CloudFormation now supports organization-wide private type sharing
```

要約に失敗したときは、先頭に警告を付けて、タイトルと URL だけで届きます（縮退運転）。

---

## 構成図

```mermaid
flowchart LR
    S["EventBridge Scheduler<br/>毎日 8:00 JST"] -->|起動| L["Lambda<br/>コンテナイメージ"]
    ECR[("ECR")] -.->|イメージ| L
    L -->|RSS取得| RSS["AWS What's New<br/>RSS"]
    L <-->|送信済みの照合・記録| D[("DynamoDB")]
    L -->|Webhook URL取得| P["SSM Parameter Store<br/>SecureString"]
    L -->|日本語で要約| B["Amazon Bedrock<br/>Claude Haiku 4.5<br/>日本国内で推論"]
    L -->|1通にまとめて投稿| SL["Slack"]
    L -.->|失敗・成功なし| CW["CloudWatch Alarm"] --> SNS["SNS"] --> M["メール通知"]
```

Terraform の状態ファイル（tfstate）は S3 バケットに置いています（図には含めていません）。

| 役割 | サービス |
|---|---|
| 定期実行 | EventBridge Scheduler |
| 処理本体 | AWS Lambda（コンテナイメージ / Python 3.12） |
| イメージ保管 | Amazon ECR |
| 送信済み記録 | Amazon DynamoDB |
| 要約 | Amazon Bedrock（Claude Haiku 4.5、日本国内の推論プロファイル） |
| 機密情報の保管 | AWS Systems Manager Parameter Store（SecureString） |
| 監視・通知 | CloudWatch Logs / CloudWatch Alarm / Amazon SNS |
| インフラ管理 | Terraform（tfstate は S3、ロックは S3 のロックファイル） |

## 処理の流れ

1. RSS を取得する
2. DynamoDB と照合し、**未送信の記事だけ**に絞る
3. Bedrock で1記事ずつ日本語2文以内に要約する（1回最大10件。超えた分はタイトルと URL だけを一覧で送る）
4. Slack に1通にまとめて送信する
5. **送信に成功した後で**、記事を「送信済み」として DynamoDB に記録する

新着が0件の日も「本日の新着はありません」と1行だけ送ります。毎朝必ず何かが届くので、届かない日は異常だとすぐにわかります。

要約（Bedrock）に失敗したときは処理を止めず、タイトルと URL だけを送ります（縮退運転）。それ以外の失敗（RSS の取得、Slack への送信など）は例外を投げて Lambda をエラー終了させ、アラームでメール通知します。

---

## 設計意図

### 1. 新着判定：DynamoDB に「送信済み」を記録する
- 「最新3件を毎回送る」だけでは、更新がない日に同じ記事が届き続けます。記事ID（RSS の guid）をキーに送信済みかを判定しています。
- **記録は送信に成功した後に書く**ようにしました。途中で失敗した記事は、次回もう一度送られます。
  「取りこぼすくらいなら、まれに重複するほうがよい」という判断です（at-least-once）。
- **オンデマンド課金**：1日1回・数十件の読み書きしかないので、容量を事前に確保する方式より安く、調整も不要です。
- **TTL（90日）**：古い記録は DynamoDB が自動で削除します（無料）。RSS に載るのは最近の記事だけなので、記録を持ち続ける意味がありません。削除用のプログラムを書かずに、テーブルの肥大化を防いでいます。

### 2. 要約：Amazon Bedrock を使う
- **AWS の中で完結**します。外部 API のキーを管理する必要がなく、権限は IAM で制御できます。
- **日本国内の推論プロファイル**（`jp.` で始まるモデルID）を使い、推論が東京・大阪リージョンの中だけで行われるようにしました。IAM でも、日本の推論プロファイル経由以外の呼び出しを許可していません。
- **Claude Haiku 4.5**：短いニュースの要約には十分な性能で、速く安価です。
- **Converse API** を使っているので、別のモデルに替えるときもモデルIDを変えるだけで済みます。

### 3. 定期実行：EventBridge Scheduler
- 従来の EventBridge ルールの cron は **UTC 固定**です。Scheduler はタイムゾーンを指定できるので、「毎朝 8:00（Asia/Tokyo）」をそのまま書けます。

### 4. 機密情報：Webhook URL は SSM Parameter Store（SecureString）
- Lambda の環境変数に置くと、コンソールで平文のまま見えてしまいます。KMS で暗号化される SecureString に移しました。
- **Terraform には本物の値を書いていません。** Terraform に書いた値は tfstate ファイルに平文で残るためです。Terraform は「入れ物」だけを作り（`ignore_changes` で上書きを防止）、値は AWS CLI で別に登録します。

### 5. 失敗に気づける作り
- 以前のコードは、Slack への送信が失敗しても常に `200 Success` を返していました。今は失敗を例外として外に出し、**CloudWatch アラーム → SNS → メール**で通知します。
- **縮退運転**：要約に失敗しても、タイトルと URL だけは届けます。その場合は Slack のメッセージ先頭に、要約に失敗したことを書き、普段見る場所で気づけるようにしています。1件目で失敗したら残りの要約は試みず、Bedrock が応答しないときも20秒で打ち切ります。
- **成功が来ないことを検知する**：起動回数からエラー回数を引いた成功回数を1時間ごとに見て、26時間ずっと0回なら ALARM にします。失敗し続ける場合と、そもそも起動しない場合の両方を検知できます。成功するまで ALARM のままなので、このアラームの OK 通知は本当に復旧したという意味になります。
- **外部への通信に制限時間を付ける**：RSS の取得と Slack への送信は10秒、Bedrock は接続5秒・応答20秒（リトライ2回）で打ち切り、固まった通信で Lambda が止まり続けないようにしています。
  （`feedparser.parse(URL)` はタイムアウトを指定できないので、取得は `requests` で行い、解析だけを feedparser に任せています）

#### 2026年10月の障害と、そこから変えたこと

| 日付 | 出来事 |
|---|---|
| 2026/10/10 | AWS 側でアカウントの確認が取れず、Bedrock の利用がアカウント単位で停止。以後、要約に失敗して Slack に1件も届かなくなる |
| 2026/11/11 | 停止に気づく。ログのエラーから、IAM の権限ではなくアカウント単位の停止だと切り分け、サポートに審査を依頼 |
| 2026/11/20 | v3 をデプロイ。縮退運転により、タイトルと URL だけの配信が復活 |
| 2026/12/11 | 審査が完了し、Bedrock が復旧 |
| 2026/12/12 | コードを変えずに、要約付きの配信に自動で戻ったことを確認 |

**約1か月気づけなかった理由**：エラーのアラームは毎朝鳴っていましたが、1日1回の処理なので5分後にはデータがなくなり、自動で OK に戻っていました。OK のメールを見て正常だと誤解していました。

**変えたこと**：エラーのアラームの OK 通知をやめ、上の縮退運転と、成功が来ないことを検知するアラームを追加しました。失敗を監視するだけでなく、成功が来ないことを監視するのが、この障害からの一番の学びです。

### 6. 最小権限の IAM
「どの操作を」「どのリソースに対して」の両方を絞っています。

| ロール | 許可していること |
|---|---|
| Lambda | 自分のロググループへの書き込み / このテーブルの読み書きだけ（削除・全件スキャン不可）/ この Webhook パラメータの読み取りだけ / SSM 経由での復号だけ / 日本の推論プロファイル経由での Bedrock 呼び出しだけ |
| Scheduler | この Lambda の起動だけ（自分のアカウントのスケジュールからに限定） |

### 7. コンテナイメージでデプロイ
- 以前の Zip デプロイでは、ライブラリのパスの問題が起きていました。Dockerfile でイメージ化し、ローカルと本番で同じ環境を再現しています。
- `requirements.txt` で**ライブラリのバージョンを固定**しています（固定しないと、ビルドのたびに違うバージョンが入りうるため）。
- ローカル環境と Lambda の CPU アーキテクチャの違いでデプロイエラーが起きたため、`--platform linux/amd64` を指定してビルドし、Lambda 側も `x86_64` に揃えています。
- 新しい Docker は、Lambda が読めない形式（マニフェストリスト）でイメージを作ることがあるため、`--provenance=false` を付けています。

### 8. Terraform での工夫
- **tfstate を S3 に置いています**。PC が壊れても記録が失われず、バケットのバージョニングで過去の状態にも戻せます。`use_lockfile`（Terraform 1.10 以降）で、DynamoDB を使わずに S3 だけで同時実行をロックしています。バケット自体は、記録の置き場所を記録で管理することはできないため、Terraform の外で作っています。
- Lambda のイメージを `latest` タグではなく**ダイジェスト**（中身から計算される一意なID）で指定しています。タグ指定だと新しいイメージを push しても Terraform が変更に気づかないためです。
- `default_tags` で全リソースに `Project` タグを付け、請求画面でこのシステムの費用だけを絞り込めるようにしています。
- **運用コストを増やさない設定**：ログの保存期間は30日（Lambda に任せると無期限）、ECR のイメージは最新5件だけ残す、push 時に脆弱性スキャン。

---

## コスト

1日1回の実行なら、Lambda・DynamoDB・EventBridge Scheduler・SSM・SNS・CloudWatch はほぼ無料枠に収まる見込みです。主にかかるのは Bedrock（1日10件程度の要約）と ECR の保存料で、月数十円程度を見込んでいます。AWS Budgets で予算アラートを設定しています。

---

## デプロイ手順

前提：AWS CLI、Terraform 1.10 以降、Docker、Bedrock で Claude Haiku 4.5 が使える AWS アカウント

```bash
# 0. tfstate 用の S3 バケットを作る（初回のみ。Terraform の外で作る）
#    バケット名を変えた場合は terraform/versions.tf の backend "s3" も合わせて書き換える
aws s3api create-bucket --bucket tfstate-<アカウントID>-aws-news-summarizer \
  --region ap-northeast-1 --create-bucket-configuration LocationConstraint=ap-northeast-1
aws s3api put-bucket-versioning --bucket tfstate-<アカウントID>-aws-news-summarizer \
  --versioning-configuration Status=Enabled

cd terraform
cp terraform.tfvars.example terraform.tfvars   # alert_email を自分のアドレスに書き換える
terraform init

# 1. ECR を先に作る（Lambda の作成にはイメージが必要なため）
terraform apply -target=aws_ecr_repository.app

# 2. イメージをビルドして push
cd ..
REPO=<アカウントID>.dkr.ecr.ap-northeast-1.amazonaws.com/aws-news-summarizer
aws ecr get-login-password --region ap-northeast-1 | docker login --username AWS --password-stdin ${REPO%%/*}
docker build --platform linux/amd64 --provenance=false -t $REPO:latest .
docker push $REPO:latest

# 3. 残りのリソースを作る
cd terraform
terraform apply

# 4. Slack の Webhook URL を登録する（Terraform の外で管理）
aws ssm put-parameter --name /news-summarizer/slack-webhook-url \
  --type SecureString --overwrite --value "https://hooks.slack.com/services/..."

# 5. 動作確認
aws lambda invoke --function-name aws-news-summarizer response.json
```

※ SNS の確認メールが届くので、「Confirm subscription」を押して通知を有効にします。
※ Windows PowerShell では `docker login` へのパイプで文字が壊れることがあるため、`cmd /c "..."` で実行します。

コードを更新したときは、手順2でイメージを push し直してから `terraform apply` すると、Lambda が新しいイメージに切り替わります。

## ディレクトリ構成

```
.
├── lambda_function.py   # 処理本体
├── Dockerfile
├── requirements.txt     # バージョン固定
└── terraform/
    ├── versions.tf      # Terraform・プロバイダのバージョン、共通タグ
    ├── variables.tf     # 環境ごとに変わる値
    ├── storage.tf       # DynamoDB・SSM パラメータ
    ├── iam.tf           # 最小権限のロール
    ├── app.tf           # ECR・Lambda・ロググループ
    ├── schedule.tf      # EventBridge Scheduler
    ├── monitoring.tf    # CloudWatch アラーム・SNS
    └── outputs.tf
```

## 今後の改善

- **アラートを Slack にも流す**：10月の障害では、メールの通知を見落としました。SNS から Slack に流し、普段見る場所で気づけるようにしたいです。
- **処理の効率化**：DynamoDB の照合を BatchGetItem でまとめ、要約を並列にして、同じ時間でより多くの記事を要約できるようにしたいです。
- **テストの追加**：AWS と Slack をモックした単体テストを CI で回す。
- **GitHub Actions でデプロイを自動化**：OIDC 連携を使い、長期のアクセスキーを GitHub に置かずにデプロイできるようにしたいです。

## 開発について

開発では生成 AI（Claude）を活用しました。何を作るか、どの案を採用するかの判断、AWS へのデプロイと動作の検証、障害の切り分けは自分で行っています。

## 変更履歴

- **v3.1**：新着が0件の日も、その旨を1行だけ Slack に送る（送らなかったのか届かなかったのかを区別するため）
- **v3**：縮退運転（要約に失敗してもタイトルと URL を送る）、成功が来ないことを検知するアラーム、Bedrock 呼び出しの制限時間、要約しない記事の一覧送信（最大50件）、tfstate の S3 移行
- **v2**：新着判定（DynamoDB）、Bedrock による日本語要約、エラー処理と監視、Webhook URL の SSM 移行、Terraform によるインフラのコード化
- **v1**：RSS の最新3件のタイトルと URL を Slack に通知（Lambda コンテナイメージ、EventBridge）
