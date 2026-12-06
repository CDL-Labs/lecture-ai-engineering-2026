
# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：
  Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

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
- STEP 4 の `cloudfront_distribution_id`：EANJXS6HEYQCC
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
  HTTP/2 401

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T17:42:53.078000+00:00 2026/12/06/[$LATEST]9465ba1dacb449948a42ac743fbb1791 Using model: us.amazon.nova-lite-v1:0
2026-12-06T17:42:55.333000+00:00 2026/12/06/[$LATEST]9465ba1dacb449948a42ac743fbb1791 Bedrock response: {"output": {"message": {"content": [{"text": "AWS Lambda は、Amazon Web Services (AWS) が提供するサーバーレスコンピューティングサービスです。ユーザーは実行中のコードやバックグラウンドで動くプロセスをホストするサーバーを管理する必要なく、関数としてコードを実行できます。以下が主な特徴です：\n\n- **サーバーレス**: サーバーの管理や運用を行わなくても、コードを実行できます。\n- **イベント駆動**: 特定のイベント（例：ファイルのアップロード、データベースの更新、HTTPリクエストなど）に応じて自動的にコードが実行されます。\n- **自動スケーリング**: 実行される関数の数は自動的にスケーリングされ、要求に応じてリソースを動的に調整します。\n- **料金体系**: 使用するコンピューティング時間に応じて課金され、アイドル状態の時間には料金がかかりません。\n\nAWS Lambda は、アプリケーションのバックエンド処理や、リアルタイムデータ処理、IoTイベント処理などに適しています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 15, "outputTokens": 221, "totalTokens": 236, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T17:42:55.339000+00:00 2026/12/06/[$LATEST]9465ba1dacb449948a42ac743fbb1791 REPORT RequestId: f0aa65b9-bc9c-4294-923c-862934c80e16      Duration: 4104.04 ms    Billed Duration: 4453 ms        Memory Size: 128 MB     Max Memory Used: 90 MB    Init Duration: 348.41 ms
```

- 気づき・疑問：
  - Terraformを利用することで、複数のAWSサービスから構成されるAIアプリケーションの環境を一括で構築できることを確認した。
  - planによって、実際に環境を変更する前に作成対象やIAMの権限を確認できるため、安全な変更管理に有効だと感じた。
  - Cognitoによる認証とAPI Gatewayによるアクセス制御を組み合わせることで、未認証ユーザーからのAPI呼び出しを拒否できることを確認した。
  - Gmailが仮パスワードとは異なる文字を認証コードとして自動抽出したとみられ、ログインに失敗した。メール本文を直接確認することで解消した。自動抽出された情報についても、原文を確認することの重要性を感じた。

## 宿題

- どこまで進んだか：基礎

- やったこと：
  - AWS SSOによる演習環境への接続
  - Terraformのstate管理用S3バケットの作成
  - フロントエンドのビルド
  - TerraformによるAWS環境の構築
  - Cognitoによるログインとパスワード変更
  - チャットボットの回答生成確認
  - 未認証APIアクセスの拒否確認
  - CloudWatch Logsによる実行結果の確認
  - Terraformのstateによる構成確認
  - Bedrockの月額利用料金の試算

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  **1. 動作確認**

  - 確認日時：2026年12月7日 02:42頃（JST）
  - 質問：AWS Lambdaとは何ですか？簡潔に説明してください。
  - 結果：AWS Lambdaの概要、サーバーレス、イベント駆動、自動スケーリング、料金体系について回答が生成された。
  - 使用モデル：Amazon Nova Lite
  - モデルID：us.amazon.nova-lite-v1:0
  - 入力トークン数：15
  - 出力トークン数：221
  - 合計トークン数：236
  - Lambda実行時間：4104.04 ms
  - 課金対象時間：4453 ms
  - 初期化時間：348.41 ms
  - 割当メモリ：128 MB
  - 最大使用メモリ：90 MB

  **2. 公開範囲**

  - CloudFrontを経由してインターネットからWeb画面にアクセスできる。
  - チャット機能を利用するにはCognitoによる認証が必要であり、管理者が登録したユーザーが利用できる構成となっている。
  - ユーザー自身による新規登録は許可されていない構成である。
  - S3バケットへの直接的なパブリックアクセスは禁止されている。
  - 認証トークンを付与せずにAPIへPOSTリクエストを送信した結果、HTTP 401 Unauthorizedが返された。
  - 未認証ユーザーからのチャットAPIの利用が制限されていることを確認した。

  **3. 構成**

  terraform state listの実行結果から、以下の構成を確認した。

  | 役割 | AWSサービス | Terraformリソース |
  | --- | --- | --- |
  | Web配信 | CloudFront | aws_cloudfront_distribution.website |
  | 静的ファイルの配置 | S3 | aws_s3_bucket.website |
  | ユーザー認証 | Cognito | aws_cognito_user_pool.chatbot |
  | APIの受付 | API Gateway | aws_api_gateway_rest_api.chatbot |
  | APIの認証 | API Gateway | aws_api_gateway_authorizer.cognito |
  | バックエンド処理 | Lambda | aws_lambda_function.chat |
  | LLMの呼び出し権限 | IAM | aws_iam_role_policy.chat_lambda_bedrock |
  | 回答生成 | Bedrock | us.amazon.nova-lite-v1:0 |
  | ログ管理 | CloudWatch Logs | aws_cloudwatch_log_group.chat_lambda |

  CloudFrontを経由してS3上のフロントエンドを配信し、Cognitoでユーザー認証を行う。認証されたリクエストをAPI Gatewayが受け付け、LambdaからBedrockを呼び出して回答を生成する。Lambdaの実行結果はCloudWatch Logsに記録される。

  **4. 月額試算**

  以下の利用条件を仮定した。

  - 利用者数：100人
  - 1人あたりの質問回数：1日10回
  - 月間利用日数：20日
  - 月間質問回数：100 × 10 × 20 = 20,000回
  - 1回あたりの入力トークン数：15
  - 1回あたりの出力トークン数：221
  - 月間入力トークン数：300,000
  - 月間出力トークン数：4,420,000

  Amazon Nova Liteのオンデマンド料金について、AWS公式ブログに掲載されている以下の単価を使用した。

  - 入力：100万トークンあたり0.06 USD
  - 出力：100万トークンあたり0.24 USD

  月額料金の計算：

  - 入力料金：300,000 ÷ 1,000,000 × 0.06 = 0.018 USD
  - 出力料金：4,420,000 ÷ 1,000,000 × 0.24 = 1.0608 USD
  - Bedrockの月額料金合計：1.0788 USD（約1.08 USD）

  参考資料：
  - https://aws.amazon.com/bedrock/pricing/
  - https://aws.amazon.com/blogs/machine-learning/demystifying-amazon-bedrock-pricing-for-a-chatbot-assistant/

  無料利用枠は考慮していない。また、今回の試算はBedrockの推論料金のみであり、Lambda、API Gateway、CloudFront、S3、Cognito、CloudWatch Logsなどの料金は含まない。実際の利用料金は質問内容や会話履歴によるトークン数の増加、利用頻度、適用される最新の料金単価によって変動する。

- AI ツールを使った箇所と、自分で確かめた範囲：
  - ChatGPTを利用して、講義資料と演習手順の整理、実行結果の確認、ログインエラーの原因調査、構成情報の整理、料金試算、提出内容の作成を行った。
  - AWS SSOへの接続、Terraformの設定とコマンド実行、チャットボットへのログイン、質問の入力、回答の確認、未認証APIアクセスの確認、CloudWatch Logsの取得、Terraformのstateの確認は自分で実施した。
  - 月額試算はAIによる計算支援を利用し、実際に取得したトークン数を計算条件として使用した。

- 気づき・疑問：
  - サーバーレス構成により、サーバー自体の運用管理を行わずにAIアプリケーションを公開できることを確認した。
  - IaCを利用することで環境構築の再現性を高められるだけでなく、変更前の確認や構成管理にも活用できると感じた。
  - 今回の試算では入力よりも出力トークンの料金が大きく、回答の長さや会話履歴の管理がコスト最適化に重要だと感じた。
  - 実際の業務システムに適用する場合は、認証・認可、IAMの最小権限化、ログに含まれる機密情報の管理、利用量の監視なども考慮する必要がある。
  - AIエージェントによるデプロイの自動化についても、変更内容や影響範囲を人間が確認・承認する仕組みを組み合わせることで、安全な運用につなげられると考えた。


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
- `terraform destroy` の最後の行：
  Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除：
  バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
