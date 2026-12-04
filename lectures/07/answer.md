# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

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
- STEP 4 の `cloudfront_distribution_id`：E1N52J98BH0SX9
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-04T02:31:47.310000+00:00 2026/12/04/[$LATEST]678b29a021474bab83afd7df2737290b Using model: us.amazon.nova-lite-v1:0
2026-12-04T02:31:49.930000+00:00 2026/12/04/[$LATEST]678b29a021474bab83afd7df2737290b Bedrock response: {"output": {"message": {"content": [{"text": "「バナナのナス、バナナス」という言葉は、少し意味が不明瞭です。それぞれの単語を分けて考えてみましょう。\n\n1. **バナナのナス**:\n   - 「バナナ」は果物の名前です。\n   - 「ナス」は野菜の名前です。\n   - 「バナナのナス」という表現は、通常の日本語では使われていません。単に「バナナ」と「ナス」を並べただけのように聞こえます。\n\n2. **バナナス**:\n   - 「バナナ」の英語形態で、「バナナス」という形は正しくないと思われます。\n\nこれらの単語が単に並べられただけであれば、意味が不明瞭です。もし何か特定の料理や食べ物に関する言葉であれば、その文脈が明確であれば、さらに詳しく説明できるかもしれません。\n\nもし何か特定の料理や食べ物に関する言葉でしたら、さらに詳しい情報を提供していただけると助かります。それとも単に言葉遊びや誤植などであれば、そのように理解しておけば良いでしょう。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 12, "outputTokens": 253, "totalTokens": 265, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T02:31:49.951000+00:00 2026/12/04/[$LATEST]678b29a021474bab83afd7df2737290b REPORT RequestId: a23b0905-663f-43b8-9c1f-946c89ea6fdc   Duration: 4503.76 ms    Billed Duration: 4838 ms       Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 333.86 ms
```

- 気づき・疑問：ログインせずにAPIを呼ぶと401が返った。手順書によればこの401はAPI GatewayがCognitoのトークンを確かめて返したものであり、Lambdaは呼ばれないためログにも出ない。つまり認証をアプリの手前のマネージドなサービスで行うことで、認証されていない要求を処理の前で止められる。また作業の途中でターミナルを開き直すとAWS_PROFILEが消え、terraform outputが認証エラーで失敗した。一方でstateはS3に置いてあるため、Codespaceを再起動しても作ったリソースの管理は続けられた。このように手元の作業環境とクラウド上の資源・記録が分かれていることを、作業の中で確かめられた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：まず演習のSTEP 1〜5としてplanを読んでからapplyし、公開URLでのログインと質問、ログイン前のAPIの401、Lambdaのログを確かめた。さらに1つの会話の中で9回質問し、Lambdaのログをファイルに保存して入力・出力のトークン数の平均を集計した。そのうえでterraform state listで作成されたリソースを一覧にし、役割との対応を整理した。最後に集計したトークン数とBedrockの料金ページの単価から、推論の月額を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：動作については、2026-12-04T02:31（UTC）の1回目の質問でモデルus.amazon.nova-lite-v1:0が使われ、入力12・出力253トークン、実行時間4503.76 ms（初期化333.86 ms）だった。さらに追加の9回の質問では会話を続けるほど入力トークンが308から3,635まで増え、9回中4回は出力が512トークンで打ち切られた（stopReasonがmax_tokens）。なお実行時間は約0.8〜5.1秒だった。公開範囲については、画面のURLを開くとログイン画面が表示されるが、ログインできるのはterraform.tfvarsのallowed_emailsに書いたアドレスだけである。また画面にCreate Accountのタブはなく、サインアップもできない。さらにAPIはCognitoのトークンがない要求に401を返すため、ログインしないと質問を送れない。構成については、画面の配信がaws_cloudfront_distribution.website（S3への接続はaws_cloudfront_origin_access_control.website）、画面ファイルの保存がaws_s3_bucket.websiteとaws_s3_object.*（一般公開はaws_s3_bucket_public_access_block.websiteで禁止）、利用者の認証がaws_cognito_user_pool.chatbot・aws_cognito_user_pool_client.chatbot・aws_cognito_user.allowed[0]、APIの入口がaws_api_gateway_rest_api.chatbot・aws_api_gateway_method.chat_post・aws_api_gateway_stage.prod（認証の確認はaws_api_gateway_authorizer.cognito）、アプリの処理がaws_lambda_function.chat、回答の生成がLambdaにBedrockの呼び出しを許可するaws_iam_role_policy.chat_lambda_bedrockとLambdaの環境変数MODEL_ID、ログがaws_cloudwatch_log_group.chat_lambda（書き込み権限はaws_iam_role_policy_attachment.chat_lambda_basic）にあたる。月額試算については、利用者50人×1日10回×15日=7,500回/月と仮定した。そのうえで1回あたりのトークン数には、追加の9回のusageの平均（入力2,289.44、出力350.11）を用いた。ただしこの平均は1つの会話で9回やりとりした場合の値であり、出力も512トークンの上限のもとでの値である。単価はus.amazon.nova-lite-v1:0の入力$0.06・出力$0.24（100万トークンあたり、Bedrock料金ページ、確認日：2026/12/04）とした。以上から、推論の月額=7,500×（2,289.44×0.06+350.11×0.24）÷1,000,000≈$1.66となった。なおLambda・API Gateway・CloudFront・S3・CloudWatch Logsの料金は含めておらず、無料利用枠の条件も確かめていない。
- AI ツールを使った箇所と、自分で確かめた範囲：AI（Claude）は手順書に沿った作業の整理やエラー時の原因の切り分けに使った。また、ログを保存・集計するコマンドの作成、及びanswer.mdの下書きにも使用した。一方でコマンドの実行と、plan・apply・curl・ログ・state listの出力の確認や、Bedrock周りは自身で実行した。
- 気づき・疑問：会話を続けるとそれまでの会話がすべて入力に含まれるため、入力トークンが毎回増えた。したがって月額は1回の質問の長さだけでなく、会話をどれだけ続けるかでも大きく変わるため、試算の前提を明示する必要があると分かった。また出力が512トークンで打ち切られ、途中で終わった回答もあった。生成量の上限は費用を抑える一方で回答の質にも影響するため、上限をどう決めるべきかが疑問として残った。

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<Account-ID>-us-east-1 を削除しました。