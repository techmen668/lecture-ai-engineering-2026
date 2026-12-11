# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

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

```text

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "EBPJ5Q63DTNO6"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

2026-12-02T06:40:58.474000+00:00 2026/12/02/[$LATEST]0be554854cf644d58177c492439e1f8b Using model: us.amazon.nova-lite-v1:0
2026-12-02T06:40:59.493000+00:00 2026/12/02/[$LATEST]0be554854cf644d58177c492439e1f8b Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、私はリアルタイムの情報にアクセスできないため、今日の日付を知ることはできません。具体的な日付を知りたい場合は、カレンダーやスマートフォンなどのデバイスをご確認ください。何か他にお手伝いできることはありますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 10, "outputTokens": 57, "totalTokens": 67, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T06:40:59.515000+00:00 2026/12/02/[$LATEST]0be554854cf644d58177c492439e1f8b REPORT RequestId: d980a5ec-d745-4aa8-ad75-6c5817f93582    Duration: 2739.53 ms    Billed Duration: 3012 msMemory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 271.97 ms
2026-12-02T06:41:18.373000+00:00 2026/12/02/[$LATEST]0be554854cf644d58177c492439e1f8b Using model: us.amazon.nova-lite-v1:0
2026-12-02T06:41:19.041000+00:00 2026/12/02/[$LATEST]0be554854cf644d58177c492439e1f8b Bedrock response: {"output": {"message": {"content": [{"text": "スペインの首都はマドリードです。マドリードはスペインの中央に位置し、政治、経済、文化の中心地として機能しています。マドリードには多くの歴史的建造物や美術館があり、観光客に人気のある都市です。何か他にお手伝いできることはありますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 80, "outputTokens": 69, "totalTokens": 149, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T06:41:19.055000+00:00 2026/12/02/[$LATEST]0be554854cf644d58177c492439e1f8b REPORT RequestId: a0de265c-0f05-448b-bf9d-dd41ab43c213    Duration: 681.69 ms     Billed Duration: 682 msMemory Size: 128 MB      Max Memory Used: 90 MB

```text

```

- 気づき・疑問：現状今日の日付というタイムリーな内容を質問した際には正確に回答することができなかった。こうした質問にも正確に回答できるようになるにはどんな仕組みを入れればよいのか気になっている。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：

基礎編

1.Terraform の作業ディレクトリへ移動し、モデル ID を確認

cd simplechat/terraform




2.動作ログを取る
ブラウザーでログインし、チャットに質問を送ってから、ターミナルで実行。

aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m \
  --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'

3.ログインなしで API を呼び、公開範囲を確認

curl -i -X POST "$(terraform output -raw chat_api_endpoint)" \
  -H 'Content-Type: application/json' \
  -d '{"message":"hello","conversationHistory":[]}'

演習と同様に 401 になるか確認。画面・API・サインアップを誰が使えるかも整理する。

4.Terraform のリソース一覧を確認

terraform state list

一覧を、アプリの構成表の役割（CloudFront、S3、Cognito、API Gateway、Lambda、Bedrock、CloudWatch Logs など）に対応づける。

5.推論の月額を試算

月の質問数を仮定し、ログのトークン数とモデルの入力・出力単価から計算する。

月額 = 質問数 ×（入力トークン数 × 入力単価 + 出力トークン数 × 出力単価）

料金ページで単価の単位を確認して計算し、利用量の前提も残す。ほかの AWS サービス料金や無料利用枠は、推論料金とは分けて確認。

6.answer.md の「宿題」欄に記録

動作・公開範囲・構成・月額試算のほか、AI を使った箇所と自分で確かめた範囲、気づきや疑問を記載。アカウント ID、メールアドレス、画面の URL は記載しない。


- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

| 記録すること | 内容 |
|---|---|
| 動作 | 時刻・・・2026-12-02T06:40:59.493000+00:00　使ったモデル・・・us.amazon.nova-lite-v1:0　トークン数・・・入力 10、出力 57（合計 67）　実行時間・・・2739.53 ms（約 2.74 秒） |
| 公開範囲 | HTTP/2 401 と表示された。 画面は URL から開けるが、利用できるのは allowed_emails に登録された利用者のみ。サインアップは無効。未ログインでの API 呼び出しは 401 となり、チャットは利用できない。|
| 構成 | 「演習で作るアプリ」の表の役割が、どのリソースにあたるかterraform state list` で一覧を表示  

data.archive_file.chat_lambda
data.aws_caller_identity.current
data.aws_cloudfront_cache_policy.caching_optimized
data.aws_cloudfront_response_headers_policy.security_headers
data.aws_iam_policy_document.chat_lambda_bedrock
data.aws_iam_policy_document.lambda_assume_role
data.aws_iam_policy_document.website_bucket
data.aws_region.current
aws_api_gateway_authorizer.cognito
aws_api_gateway_deployment.chatbot
aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
aws_api_gateway_integration.chat_post
aws_api_gateway_integration.options["chat"]
aws_api_gateway_integration.options["root"]
aws_api_gateway_integration_response.options["chat"]
aws_api_gateway_integration_response.options["root"]
aws_api_gateway_method.chat_post
aws_api_gateway_method.options["chat"]
aws_api_gateway_method.options["root"]
aws_api_gateway_method_response.options["chat"]
aws_api_gateway_method_response.options["root"]
aws_api_gateway_resource.chat
aws_api_gateway_rest_api.chatbot
aws_api_gateway_stage.prod
aws_cloudfront_distribution.website
aws_cloudfront_origin_access_control.website
aws_cloudwatch_log_group.chat_lambda
aws_cognito_user.allowed[0]
aws_cognito_user_pool.chatbot
aws_cognito_user_pool_client.chatbot
aws_iam_role.chat_lambda
aws_iam_role_policy.chat_lambda_bedrock
aws_iam_role_policy_attachment.chat_lambda_basic
aws_lambda_function.chat
aws_lambda_permission.api_gateway
aws_s3_bucket.website
aws_s3_bucket_cors_configuration.website
aws_s3_bucket_policy.website
aws_s3_bucket_public_access_block.website
aws_s3_object.config_js
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
aws_s3_object.index_html  |
| 月額試算 |1.1 か月の質問数を仮定　月間質問数の仮定： 在庫管理アプリのFAQチャット機能をローンチ初期に利用者10人が使い、1人あたり1日2回、月20日利用すると想定する。　10人 × 2回／日 × 20日 = 月400回
2. 1 回あたりの入力・出力のトークン数・・・{"inputTokens": 10, "outputTokens": 57, "totalTokens": 67, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}　STEP 5 のログの `usage` で確認
3. 使ったモデル（`terraform output model_id`）の入力・出力の単価・・・input tokens 0.06 USD （Price per 1M） output tokens 0.24USD （Price per 1M）
4. 推論の月額 = 質問数 400 ×（入力トークン数　10 × 入力単価 0.06USD＋ 出力トークン数 67 × 出力単価 0.24USD）/100万（トークン単価の統一）で計算。0.0.006672USDとなり、日本円で0.107223￥

Lambda・API Gateway・CloudFront・S3・CloudWatch Logs にも、利用量に応じた料金がかかります。無料利用枠を引く前の金額で計算し、無料利用枠の条件は別に確かめます。 |

- AI ツールを使った箇所と、自分で確かめた範囲：

ログの確認箇所、段階別に何をやるかを確かめる部分でAIツールを使った。

- 気づき・疑問：　計算を進める中で、AWSの料金サイトではper 1M tokensとあり、百万トークン当たりという前提があるのを見逃していた。10人の利用でも100万円以上するのか？と衝撃を受けたが、単位の統一は気を付けないと実際の仕事でも大きな見積もりミスになりうるなと感じた。トークン数は今回は最初に質問した記録から引っ張っているが、続けて質問や複数回の質問によっても変化があるのかどうかは気になる。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：terraform.tfvarsのterraform.model_id = "us.amazon.nova-micro-v1:0"に変更。
- plan の差分（最後の行と、変わるリソース）：最後の行：Plan: 0 to add, 1 to change, 0 to destroy.　変わるリソース： aws_lambda_function.chat（in-place）。環境変数 MODEL_ID が us.amazon.nova-lite-v1:0 から us.amazon.nova-micro-v1:0 に変更。
- 変更の前後の結果（同じ質問での違い）：

今回のログから、**Nova Micro への切り替えが反映され、質問が処理された**と確認できます。変更前の Nova Lite のログと比べると、次のようになります。

| 確認項目 | 変更前：Nova Lite | 変更後：Nova Micro |
|---|---:|---:|
| モデル | `us.amazon.nova-lite-v1:0` | `us.amazon.nova-micro-v1:0` |
| 入力トークン | 10 | 10 |
| 出力トークン | 57 | 92 |
| 合計トークン | 67 | 102 |
| Lambda の `Duration` | 2739.53 ms | 2650.87 ms |
| 応答 | リアルタイムの日付は分からない旨 | 同様に分からない旨。やや詳しい説明 |

今回の応答は前より長く、出力トークンが増えている。実行時間は今回のほうが少し短いが、1回ずつの測定では実行環境などの影響もあるため、速さの差がモデル変更によるものとは断定できない。また、どちらもリアルタイム情報には答えられていない。モデル変更だけではリアルタイム情報を取得できるようにはならなかった。

- 戻し方と、戻した結果：

戻し方： terraform.tfvars の model_id を us.amazon.nova-lite-v1:0 に戻した。plan で aws_lambda_function.chat の in-place 更新（MODEL_ID の変更）のみであることを確認し、apply した。

戻した結果： 同じ質問をチャットに送り、ログの Using model: が us.amazon.nova-lite-v1:0 に戻ったことを確認した。ログでは入力100トークン、出力72トークン（合計172）、Lambda の Duration は2829.08 ms（約2.83秒）。応答は、リアルタイムの情報は提供できず、端末のカレンダーや時計を確認するよう案内する内容だった。


### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Google Gemini API、`gemini-3.5-flash-lite`
- API の仕様（認証・リクエストとレスポンスの形）：`generateContent` に POST し、`x-goog-api-key` ヘッダーで認証。会話は `contents` の `role`（`user` / `model`）と `parts` の `text` で送り、生成設定は `generationConfig` に指定した。回答は `candidates[0].content.parts[0].text`、利用量は `usageMetadata` から確認した。
- API キーの渡し方：Codespaces の `GEMINI_API_KEY` を AWS Secrets Manager の `simplechat/gemini-api-key` に保存。Terraform ではシークレットの ARN のみを Lambda に渡し、Lambda 実行ロールには対象シークレットへの `secretsmanager:GetSecretValue` のみを許可した。キーの値は Terraform や Git に含めていない。
- 観測した失敗と、その原因・修正の根拠：API 呼び出しの失敗はなかった。リアルタイムの日付を尋ねたところ、Gemini は現在の日付・時刻を確認できないと回答した。
- 動作の結果（Lambda のログなど）：切り替え時の plan は `1 to add, 1 to change, 1 to destroy`。Gemini 用のシークレット読み取り権限を追加し、Lambda を更新、Bedrock 用権限を削除した。apply は `1 added, 1 changed, 1 destroyed` で完了。ログで `Using model: gemini-3.5-flash-lite` を確認。`usageMetadata` は入力10、出力41、合計51トークン。Lambda の `Duration` は3148.98 ms（約3.15秒）。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：未実施。教材の「発展1を終えたら元に戻す」の手順で Nova Lite に戻し、plan と動作を確認してから記録する。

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
