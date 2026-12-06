# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- Lambda の設定（apply 後に terraform state show で表示したもの）：

```text
# aws_lambda_function.chat:
resource "aws_lambda_function" "chat" {
    architectures                  = [
        "x86_64",
    ]
    arn                            = "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat"
    code_sha256                    = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
    code_signing_config_arn        = null
    description                    = null
    filename                       = "./.build/chat_lambda.zip"
    function_name                  = "simplechat-chat"
    handler                        = "index.lambda_handler"
    id                             = "simplechat-chat"
    image_uri                      = null
    invoke_arn                     = "arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat/invocations"
    kms_key_arn                    = null
    last_modified                  = "2026-12-06T05:25:34.512+0000"
    layers                         = []
    memory_size                    = 128
    package_type                   = "Zip"
    publish                        = false
    qualified_arn                  = "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat:$LATEST"
    qualified_invoke_arn           = "arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat:$LATEST/invocations"
    region                         = "us-east-1"
    reserved_concurrent_executions = -1
    response_streaming_invoke_arn  = "arn:aws:apigateway:us-east-1:lambda:path/2021-11-15/functions/arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat/response-streaming-invocations"
    role                           = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-chat-lambda-role"
    runtime                        = "python3.14"
    signing_job_arn                = null
    signing_profile_version_arn    = null
    skip_destroy                   = false
    source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
    source_code_size               = 4171
    source_kms_key_arn             = null
    tags                           = {}
    tags_all                       = {
        "Environment" = "Dev"
        "ManagedBy"   = "Terraform"
        "Project"     = "simplechat"
    }
    timeout                        = 30
    version                        = "$LATEST"

    environment {
        variables = {
            "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
            "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
        }
    }

    ephemeral_storage {
        size = 512
    }

    logging_config {
        application_log_level = null
        log_format            = "Text"
        log_group             = "/aws/lambda/simplechat-chat"
        system_log_level      = null
    }

    tracing_config {
        mode = "PassThrough"
    }
}
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の cloudfront_distribution_id：E3LT075SYTJ4TR
- STEP 5 のログイン前の API の結果：401
- STEP 5 の Lambda のログ：

```text
Using model: us.amazon.nova-lite-v1:0
Bedrock response の usage: {"inputTokens": 2, "outputTokens": 50, "totalTokens": 52}
REPORT: Duration 574.43 ms  Billed Duration: 2908 ms  Memory Size: 128 MB  Max Memory Used: 90 MB  Init Duration: 332.70 ms
```

- 気づき・疑問：SSO の設定ミスでログインできなかったが、アクセスキーの環境変数に切り替えて解決した。保存した plan は、アカウント ID の不一致があると適用できなかった。

## 宿題

- どこまで進んだか：基礎
- やったこと：初回デプロイを完了し、画面から質問して回答を確認した。
- 基礎の記録：
  - 動作：Amazon Nova Lite（us.amazon.nova-lite-v1:0）で回答が返った。トークン数は入力2・出力50。Lambda の課金時間は 2908 ms（初回起動 333 ms を含む）、メモリは 128 MB 中 90 MB。
  - 公開範囲：画面は CloudFront の URL で配信され、ログイン（Cognito）が必要。使えるのは allowed_emails に登録したアドレスだけで、サインアップはできない。ログインなしで API を呼ぶと 401 が返り、Lambda は呼ばれない。
  - 構成：画面の配信は CloudFront、画面ファイルの保存は S3、認証は Cognito、API の入口は API Gateway、アプリの処理は Lambda、回答の生成は Bedrock（Nova Lite）、ログは CloudWatch Logs。
  - 月額試算：1か月 20,000 回（100人 × 1日10回 × 20日）を仮定。1回あたり入力2・出力50トークン（ログの usage）。単価は入力 0.06ドル・出力 0.24ドル（100万トークンあたり）。20,000 × (2 × 0.06 + 50 × 0.24) / 1,000,000 ≒ 0.24ドル／月。短い質問1回の値なので、会話履歴が入る実際の利用ではもっと増える。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は別で、無料利用枠は引いていない。
- AI ツールを使った箇所と、自分で確かめた範囲：エラーの切り分けとコマンドの案内に AI を使った。デプロイ、ログイン、回答、401、ログの確認は自分で実行して確かめた。
- 気づき・疑問：実装・発展1・発展2 は未実施。

## 片付け

- 片付けの状況：後で行う（予定の時期：宿題の期限後）
