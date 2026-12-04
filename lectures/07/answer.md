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
- STEP 4 の `cloudfront_distribution_id`：E186OJS58T9GG8
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text

```

- 気づき・疑問：チャット画面にログインして質問を送ると回答が返り、CloudWatch LogsでもLambdaがBedrockのNova Liteを呼び出して処理を終えたことを確認できた。一方、回答はQLoRAの「Q」を「Quality」と誤って説明し、4ビット量子化にも触れていなかった。アプリの動作と回答内容の正しさは、それぞれ確認する必要があると分かった。
## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎（初回デプロイ・動作確認・月額試算まで）
- やったこと：Terraformの変更計画を確認して講座用AWS環境に適用した。デプロイ後に、チャット画面へのログイン、回答の生成、未認証時のAPI応答、Lambdaの実行ログを確認した。
- 基礎の記録：
  - 動作：LoRAとQLoRAの違いを質問し、BedrockのNova Liteから回答を得た。ログでは入力15トークン、出力100トークン、Lambdaの課金対象時間3.335秒を確認した。
  - 公開範囲：CloudFrontからログイン画面を開けた。許可したメールアドレスでログインでき、認証トークンを付けずにチャットAPIを呼ぶと `HTTP/2 401` が返った。
  - 構成：S3に保存した画面をCloudFrontが配信し、Cognitoが利用者を認証する。チャットのリクエストはAPI GatewayからLambdaに届き、LambdaがBedrockを呼び出す。実行結果はCloudWatch Logsで確認した。
  - 月額試算：月1,000回の質問を仮定した。実測した入力15・出力100トークンを1回分として、講義資料のNova Lite単価で計算すると、Bedrockは月0.0249 USDとなる。Lambdaは課金対象時間3.335秒・メモリ128 MBとし、x86の実行料金とリクエスト料金を合わせて月約0.00715 USDと見積もった。無料枠適用前の2サービスの小計は月約0.032 USDで、API Gateway、CloudFront、S3、Cognito、CloudWatch Logsの料金は別途かかり得る。
- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTを作業手順の整理、AWS CLIの認証エラーの切り分け、月額試算の計算と文章の整理に使った。Terraformの計画と適用結果、ログイン後の回答、未認証時の401、Lambdaのログは自分の環境で確認した。
- 気づき・疑問：月額費用は、質問回数に加えて回答の長さやLambdaの実行時間にも左右されると分かった。今回の試算は1回の計測に基づくので、質問の種類を変えて複数回測ると、より実際の利用に近い見積もりができると考えた。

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

- 片付けの状況：済
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除：`delete-state-bucket.sh` で `simplechat-tfstate-<ACCOUNT_ID>-us-east-1` を確認した。最終行は「バケットが見つかりません。削除するものはありません。」だった。