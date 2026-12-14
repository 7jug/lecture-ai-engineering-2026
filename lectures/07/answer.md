# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E2Y7N2CC0KS8P8
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-14T06:06:20.420000+00:00 2026/12/14/[$LATEST]bb907ef32cd8414d83d8f69281093698 Using model: us.amazon.nova-lite-v1:0
2026-12-14T06:06:21.221000+00:00 2026/12/14/[$LATEST]bb907ef32cd8414d83d8f69281093698 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！お元気ですか？今日は何かお手伝いできることがあれば教えてくださいね。質問や話したいことがありましたら、いつでも気軽に話してください。元気な挨拶をありがとう！😊✨"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 55, "totalTokens": 58, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T06:06:21.241000+00:00 2026/12/14/[$LATEST]bb907ef32cd8414d83d8f69281093698 REPORT RequestId: 464ef8a0-3379-42f5-bc38-2f6bd22ded44    Duration: 2606.68 ms        Billed Duration: 2944 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 336.58 ms
```

- 気づき・疑問：自分のアカウントの Bedrock で応答し、共有の Bedrock は使わなかった

## 宿題

- どこまで進んだか：基礎
- やったこと：初回デプロイを完了し、ログ・公開範囲・構成・月額を確認した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-14 06:06 UTC、us.amazon.nova-lite-v1:0、入力 3・出力 55 トークン、Duration 2606.68 ms（Init 336.58 ms）
  - 公開範囲：画面の URL は誰でも開けるが、チャットは allowed_emails の自分だけがログインして使える。サインアップはできない。ログインしないと API は 401 で、Lambda まで届かない
  - 構成：配信 aws_cloudfront_distribution.website／画面ファイル aws_s3_bucket.website・aws_s3_object.*／認証 aws_cognito_user_pool.chatbot・aws_cognito_user.allowed[0]／API aws_api_gateway_rest_api.chatbot・aws_api_gateway_authorizer.cognito／処理 aws_lambda_function.chat／回答 aws_iam_role_policy.chat_lambda_bedrock（モデルは環境変数 MODEL_ID）／ログ aws_cloudwatch_log_group.chat_lambda
  - 月額試算：100 人 × 1 日 10 回 × 20 日 = 20,000 回。Nova Lite（バージニア北部・Standard）入力 USD 0.06／1M、出力 USD 0.24／1M。20,000 ×（3 × 0.06 ＋ 55 × 0.24）／1,000,000 ≒ USD 0.27／月。会話を続けると入力が増える
- AI ツールを使った箇所と、自分で確かめた範囲：手順の解説と記録の整理に使った。コマンドの実行と、出力・ログ・料金ページの値は自分で確かめた
- 気づき・疑問：推論の費用は小さく、実際はほかのサービスの料金や会話履歴による入力の増加が効きそう

## 片付け

- 片付けの状況：
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：