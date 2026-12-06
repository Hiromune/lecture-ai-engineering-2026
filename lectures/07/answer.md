# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（アカウント ID は伏せています）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E1KPPEPD54M8UM`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（`Using model`・`Bedrock response`・`REPORT` の行）：

```text
2026-12-06T13:56:00.180000+00:00 2026/12/06/[$LATEST]baa2a68f972844929c99e5d8151c3f66 Using model: us.amazon.nova-lite-v1:0
2026-12-06T13:56:01.299000+00:00 2026/12/06/[$LATEST]baa2a68f972844929c99e5d8151c3f66 Bedrock response: {"output": {"message": {"content": [{"text": "クラウドとは、インターネットを通じてデータやアプリケーションの処理・保存を行うサービスやインフラの総称です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 14, "outputTokens": 27, "totalTokens": 41, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T13:56:01.319000+00:00 2026/12/06/[$LATEST]baa2a68f972844929c99e5d8151c3f66 REPORT RequestId: ad938673-2e6c-4753-88b3-427573d21234    Duration: 2899.93 ms    Billed Duration: 3242 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 342.05 ms
```

- 気づき・疑問：画面が開くことに加え、ログイン後に回答が返ることと、認証情報を付けない API 呼び出しが 401 で拒否されることを別々に確認した。`terraform output -raw` の出力には末尾の改行がなく、直後にターミナルのプロンプトが続いていたため、URL のコピー範囲に注意が必要だった。初回ログインで認証エラーになったが、登録ユーザーが有効で `FORCE_CHANGE_PASSWORD` の状態であることを確認し、招待メールを再送した後にアプリが動作した。再送時、AI が最初に案内した内部ユーザー名では `Username should be an email.` となり、登録メールアドレスを指定するよう修正した。AI のコマンドも、実際のエラーとサービスの仕様に照らして確認する必要があると分かった。

## 宿題

- どこまで進んだか：基礎
- やったこと：`lec07-start` から `lec07` ブランチを作成し、Codespaces を Rebuild した。AWS SSO で配布アカウント・Student ロールを確認し、Nova Lite の呼び出しを確認した。S3 の state 保存先と画面のビルドを用意し、設定ファイルに実行先アカウントと許可するメールアドレスを設定した。Terraform の初期化・構文検証・plan を行い、36 件の作成のみで変更・削除がない計画を適用した。公開画面、認証、チャットの回答、未認証 API の拒否、Lambda のログを確認し、推論の月額を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算）：

### 動作

- 確認日時：2026-12-06 22:56 頃（日本時間）。ログは 2026-12-06 13:56 頃（UTC）。
- ログイン後に質問し、「クラウドとは、インターネットを通じてデータやアプリケーションの処理・保存を行うサービスやインフラの総称です。」という回答が返ることを確認した。
- 使用モデル：`us.amazon.nova-lite-v1:0`。ログの `Using model` で確認した。
- 1 回の実測トークン数：入力 14、出力 27、合計 41。キャッシュ読み取り・書き込みはともに 0。
- Lambda の実行時間：2,899.93 ms。課金対象時間：3,242 ms。初期化時間：342.05 ms。
- 設定メモリ：128 MB。最大使用メモリ：90 MB。
- 認証情報を付けずに API を呼び出すと `HTTP/2 401` が返った。

### 公開範囲

- 画面の入口は CloudFront から配信され、URL にアクセスするとログイン画面を開ける。
- チャット API は Cognito のトークンで認証する設定であり、未認証での POST は実際に 401 で拒否された。
- `allowed_emails` に設定した 1 人を Cognito に登録した。plan の `allow_admin_create_user_only = true` を確認し、利用者が自由にサインアップできない構成であることを確認した。
- S3 の画面保存用バケットは、plan でパブリックアクセスブロックがすべて有効になっていた。配信は CloudFront 経由とする構成である。
- アカウント ID・メールアドレス・パスワード・トークン・公開 URL は提出文に記載していない。

### 構成

plan と apply の結果、および実行ログを基に、役割を次のように整理した。

| 役割 | サービス・リソース |
|---|---|
| 画面配信 | CloudFront：`aws_cloudfront_distribution.website` |
| 画面ファイルの保存 | S3：`aws_s3_bucket.website` と画面・設定用の S3 オブジェクト |
| 利用者認証 | Cognito：`aws_cognito_user_pool.chatbot`、クライアント、許可ユーザー |
| API の入口・認証 | API Gateway：`aws_api_gateway_rest_api.chatbot`、Cognito authorizer、`POST /chat` |
| アプリの処理 | Lambda：`aws_lambda_function.chat`（Python 3.14、128 MB、タイムアウト 30 秒） |
| 回答生成 | Amazon Bedrock：Amazon Nova Lite |
| 実行ログ | CloudWatch Logs：`/aws/lambda/simplechat-chat`（保存期間 7 日の設定） |
| Terraform の管理記録 | 準備スクリプトで用意した S3 バックエンドに state を保存 |

### 月額試算

- 利用量の仮定：100 人 × 1 日 10 回 × 月 20 日 = 月 20,000 回。
- 毎回の入力を 14 トークン、出力を 27 トークンと仮定した。今回の短い質問 1 回のログを用いた試算であり、通常利用全体の平均を測定したものではない。
- モデルと条件：Nova Lite、`us-east-1`、通常のオンデマンド推論。無料枠・割引・バッチ・キャッシュ割引は差し引かない。
- 2026-12-06 に参照した AWS 公式料金表では、入力は 1,000 トークンあたり 0.00006 USD（100 万あたり 0.06 USD）、出力は 1,000 トークンあたり 0.00024 USD（100 万あたり 0.24 USD）。
- 入力：20,000 × 14 = 280,000 トークン → 280,000 ÷ 1,000 × 0.00006 = 0.0168 USD／月。
- 出力：20,000 × 27 = 540,000 トークン → 540,000 ÷ 1,000 × 0.00024 = 0.1296 USD／月。
- 推論の月額：0.0168 + 0.1296 = **0.1464 USD／月（約 0.15 USD）**。
- これは Bedrock の推論費用のみで、AWS 全体の月額ではない。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs・Cognito 等の費用は別途確認・加算する。会話履歴や長い回答が増えると、この試算よりトークン数・費用が増える。
- 参照：[Amazon Bedrock 料金ページ](https://aws.amazon.com/bedrock/pricing/)、[AWS 公式料金表（us-east-1）](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonBedrock/current/us-east-1/index.json)。料金表の公開日時は 2026-12-04、該当単価の適用日は 2026-12-01。`Nova Lite`／`On-demand Inference` の入力・出力単価を使用した。

- AI ツールを使った箇所と、自分で確かめた範囲：コマンドの案内、plan の読解、認証エラーの切り分け、構成とログの整理、公式料金の調査・計算、提出文の作成に ChatGPT を利用した。自分で Codespaces のコマンド実行、AWS の接続先確認、メール確認とパスワード設定、アプリの画面操作を行い、回答が返ることとターミナルの実行結果を確認して AI に共有した。AI が示した再送コマンドの誤りは実行時のエラーで確認し、修正後の手順を実行した。
- 気づき・疑問：デプロイ成功だけでなく、利用者としての動作、認証による拒否、裏側の実行ログまで確認することで、アプリが意図した経路で動いていることを確かめられた。料金はモデル名だけで決まらず、質問数と入出力トークン数に依存し、短い質問 1 回の試算を長い会話にそのまま当てはめることはできないと分かった。

### 実装 の記録

未実施。今回は基礎まで取り組んだ。

### 発展1 の記録

未実施。

### 発展2 の記録

未実施。

## 片付け

- 片付けの状況：後で行う（予定の時期：基礎課題の提出後、この作業を終えるまでに実施予定）。
- `terraform destroy` の最後の行：未実施。実施後に追記する。
- state 用のバケットの削除：未実施。実施後にアカウント ID を伏せて結果を追記する。
