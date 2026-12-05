# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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
      + source_code_hash               = "Tf6GROGmQBBqqxUwDNYKYvaOQ3gnNySAVtzR1s0yOrA="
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
- STEP 4 の `cloudfront_distribution_id`：`E21I1EXP0VQ08V`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`（本文は `{"message":"Unauthorized"}`）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T10:45:13.562000+00:00 2026/12/05/[$LATEST]52a7441a1b844dafa3b638db48b31013 Using model: us.amazon.nova-lite-v1:0
2026-12-05T10:45:14.568000+00:00 2026/12/05/[$LATEST]52a7441a1b844dafa3b638db48b31013 Bedrock response: {"output": {"message": {"content": [{"text": "クラウドとは、インターネットを通じてリモートでデータやサービスを提供する技術やサービスの総称です。これにより、ユーザーは物理的なハードウェアやソフトウェアを設置する必要なく、オンデマンドで必要なリソースを利用できます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 14, "outputTokens": 57, "totalTokens": 71, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T10:45:14.583000+00:00 2026/12/05/[$LATEST]52a7441a1b844dafa3b638db48b31013 REPORT RequestId: 5706d31c-9e31-418e-be53-93b66d8dddc1	Duration: 2733.61 ms	Billed Duration: 3131 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 397.08 ms
```

- 気づき・疑問：plan で「36 to add, 0 to destroy」を先に見てから apply したので，何が作られるか分かった状態で進められた．ログインせずに API を叩くと 401 で止まり，Lambda まで届かないことも確認できた．1回の質問は約2.7秒，トークンは入力14・出力57で，費用はほぼゼロだった．Bedrock の権限が `Resource = "*"` で全モデルを呼べるのは広すぎないか気になった．

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 5 までを終え，ログ・`terraform state list`・料金を確かめて，動作・公開範囲・構成・月額試算をまとめた．作業は Codespaces ではなく，手元の Docker のコンテナ（Terraform 1.17.2・AWS CLI v2・Node LTS）で行った．
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-05 10:45（UTC）に1回質問．モデルは `us.amazon.nova-lite-v1:0`（自分のアカウントの Bedrock．共有の Bedrock への切り替えはなし）．トークンは入力14・出力57，`stopReason` は `end_turn`．Lambda の実行時間は約2.7秒（課金3.1秒），メモリ 90/128 MB，初回なので `Init Duration` が約0.4秒あった．
  - 公開範囲：
    - 画面の URL は誰でも開ける（HTTP 200）．ただし S3 は直接公開しておらず，CloudFront 経由でしか読めない．
    - API はログインしていないと 401 で止まる．API Gateway が Cognito のトークンを確かめるので，Lambda まで届かない．
    - サインアップはできない．ログインできるのは `allowed_emails` に書いた自分のアドレス1つだけ．
    - ログインしないと，質問（API の呼び出し）ができない．
  - 構成（`terraform state list` より）：
    | 役割 | リソース |
    |---|---|
    | 画面の配信（CDN） | `aws_cloudfront_distribution.website`，`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website`，`aws_s3_object`（`index_html`・`config_js`・`frontend` の2ファイル），`aws_s3_bucket_policy`・`aws_s3_bucket_public_access_block` |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`，`aws_cognito_user_pool_client.chatbot`，`aws_cognito_user.allowed[0]` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`，`aws_api_gateway_authorizer.cognito`，`aws_api_gateway_method.chat_post`，`aws_api_gateway_integration.chat_post`，`aws_api_gateway_stage.prod` ほか |
    | アプリの処理 | `aws_lambda_function.chat`，`aws_iam_role.chat_lambda`，`aws_lambda_permission.api_gateway` |
    | 回答の生成 | `aws_iam_role_policy.chat_lambda_bedrock`（Bedrock 自体は作らず，呼ぶ権限だけ） |
    | ログ | `aws_cloudwatch_log_group.chat_lambda`（保持7日） |
  - 月額試算：
    - 前提：100人 × 1日10回 × 20日 = 20,000回／月．単価は AWS の価格 API（Price List）で確認した us-east-1 の Nova Lite（Standard）で，入力 $0.06・出力 $0.24（100万トークンあたり）．
    - 実測（1回 入力14・出力57）のまま：20,000 ×（14 × 0.06 + 57 × 0.24）÷ 100万 ≒ **$0.29／月**
    - 会話を続けて履歴が入力に乗る場合（1回 入力2,000・出力500 と仮定）：40M × 0.06 + 10M × 0.24 = **$4.80／月**
    - 参考（無料利用枠を引く前）：Lambda は 20,000 × 3.1秒 × 0.125GB ≒ 7,830 GB秒 × $0.0000166667 ＋ リクエスト $0.20/100万 ≒ $0.13，API Gateway（REST）は $3.50/100万 × 0.02M ≒ $0.07．CloudFront・S3・CloudWatch Logs は今回の量ならごくわずか．
- AI ツールを使った箇所と、自分で確かめた範囲：Claude Code に，コンテナの準備・コマンドの実行・plan の要約・料金の確認・answer.md の下書きをしてもらった．AWS のログイン（デバイスコードの承認），plan の件数と権限を見て apply を判断したこと，画面でのログインと質問，招待メールの確認は自分で行った．
- 気づき・疑問：入力トークンは会話を続けるほど増えるので，月額は「質問数」より「会話の長さ」で大きく変わると思った．費用の大半は LLM で，Lambda や API Gateway は数十セント程度だった．料金ページは表が動的に出るので，価格 API で確かめるほうが確実だった．

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済（2026-12-05）
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 36 destroyed.`（`terraform plan -destroy -out=destroy.tfplan` で削除対象が36件だけなのを確かめてから，その計画を `terraform apply` したため，この表示になった）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
- 残存確認：AWS CLI で S3・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs・IAM ロール・Secrets Manager を確認し，simplechat のリソースはすべて0件だった．
