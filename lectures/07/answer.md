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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "E1L1MS2PA6JYFV"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、リアルタイムの情報は提供できません。最新の天気情報を確認するには、天気予報のウェブサイトやアプリ、NHKの天気予報などを利用することをお勧めします。東京の天気は日々変化するため、最新情報を得ることが重要です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 9, "outputTokens": 64, "totalTokens": 73, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
```

- 気づき・疑問：
     単なるチャットボットをデプロイするだけでも、必要な情報や設定を施さなければならず、それさえもAWSの機能を使っているため、実際に自分のアプリやシステムをデプロイする時は、より深くAWSの機能とのつながりを考えなければならないんだろうと感じた。また現在では費用に関してはあまり考えていないが、実際のサービスを運用する際にはAPIの使用量やデータの保存などにかかる費用なども考えなくてはならず、さらなる奥深さを感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：別ブラウザでのログイン、間違ったメールアドレスからのログイン試行
- 基礎の記録：
     動作
          Using model: us.amazon.nova-lite-v1:0
          "inputTokens": 9, "outputTokens": 64, "totalTokens": 73
          実行時間 : 約3秒
     公開範囲
          別ブラウザでも問題なくアドレスとパスワードで、ログイン可能、間違ったアドレス、パスワードはエラー
     表の役割
          ・画面の配信（CloudFront）
          ・画面ファイルの保存（S3）
          ・利用者の認証（Cognito）
          ・API の入口（API Gateway）
          ・アプリの処理（Lambda）
          ・回答の生成（Bedrock）
          ・ログ（CloudWatch Logs）
     月額料金
          利用者50人が1日30回の質問を30日間毎日すると仮定した場合、
          50 x 30 x 30 = 45000
          45000 x (0.06 x 9 + 0.24 x 64) = $0.7155
          約 107 円(1ドル＝150円)

- AI ツールを使った箇所と、自分で確かめた範囲：
     試算の計算をAIで行い、ログインの試行や公開範囲の確認は自分で行った
- 気づき・疑問：
     AWS コンソールの使い方が難しい。必要な情報の確認方法などをAIに聞きながら確かめた。特に認証周りの確認に手間取った。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
     1. チャット画面の表示を白背景に黒文字から、黒背景の白文字に変更。
          理由は黒背景・白文字に慣れていてみやすいと思っているから。
     2. 日本語入力の際に Enter ですぐに質問が送信されないように変更。
          漢字変換の Enter でも質問が投稿されてしまっていたため使いづらかったから。
- plan の差分（最後の行と、変わるリソース）：
     Plan: 2 to add, 1 to change, 2 to destroy.
     aws_s3_object.frontend["assets/index-Bf5bGsSO.css"] will be created
     aws_s3_object.frontend["assets/index-Dh7HOnsx.js"] will be created
     aws_s3_object.frontend["assets/index-CcxwEGk7.css"] will be destroyed
     aws_s3_object.frontend["assets/index-Y9S7VBKr.js"] will be destroyed
     aws_s3_object.index_html will be updated in-place

- 変更の前後の結果（同じ質問での違い）：
     変更点はfrontend 領域のため、質問での違いはない。
     画面の表示は自分の好みになって満足である。
- 戻し方と、戻した結果：
     変更を加える前であれば、git の差分を見ればよく、
     git diff simplechat/frontend/src/　で違いを確認できる。
     もしコミットした場合はgit revert <コミットID> で戻すか、AIなどで色の変更を行えば戻すことは可能である。
     Plan: 2 to add, 1 to change, 2 to destroy.

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
     gemini API への接続
     モデル：gemini-3.5-flash-lite
- API の仕様（認証・リクエストとレスポンスの形）：
     • 認証：ヘッダー x-goog-api-key に Gemini API キーを設定
     • リクエスト（JSON）:
          会話履歴は contents 配列で渡し、各要素を {"role": "user" | "model", "parts": [{"text": "..."}]} の形にする（画面との conversationHistory は assistant のまま維持し、Gemini
          送信時のみ assistant → model に変換）。
          生成パラメータは generationConfig（maxOutputTokens: 512, temperature: 0.7, topP: 0.9）で指定。
     • レスポンス（JSON）:
          回答本文：candidates[0].content.parts 内の text（思考パートがある場合は除外して連結）
          トークン数：usageMetadata（promptTokenCount / candidatesTokenCount / totalTokenCount）
          その他：modelVersion（実際に使われたモデル）、candidates[0].finishReason

- API キーの渡し方：
     AWS Secrets Manager に保存
     data "aws_secretsmanager_secret" でシークレットの ARN のみ参照
     Lambda の実行ロールに、このシークレット ARN のみを対象とした secretsmanager:GetSecretValue 権限を付与。
     Lambda には環境変数 GEMINI_API_KEY_SECRET_ARN として ARN のみ を渡す
     実行時に boto3.client...  でキーを取得し、毎回呼び出さないようグローバル変数にキャッシュ
     Plan: 1 to add, 1 to change, 0 to destroy.
     aws_iam_role_policy.chat_lambda_secrets will be created
     aws_lambda_function.chat will be updated in-place

- 観測した失敗と、その原因・修正の根拠：
     403 の権限不足エラーの発生
     原因:ローカルでの開発に変えたため、GEMINI＿API_KEYが .env にはあったものの、環境変数にはなかったため、 curl, aws コマンドで読み取ることができずに失敗
     環境変数に設定したところ、成功した

- 動作の結果（Lambda のログなど）：
     Using model: gemini-3.5-flash-lite
     Gemini response: { ...
     "usageMetadata": {"promptTokenCount": 120, "candidatesTokenCount": 11, "totalTokenCount": 131, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 120}], "serviceTier": "standard"}, "modelVersion": "gemini-3.5-flash-lite", "responseId": "vx8Sa6KpG9Xc0_gP-OvusQg"}

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
     Plan: 0 to add, 1 to change, 1 to destroy.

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
     シークレットの削除：
     aws secretsmanager delete-secret --secret-id simplechat/gemini-api-key --force-delete-without-recovery
     {
     "ARN": "arn:aws:secretsmanager:us-east-1:852117853917:secret:simplechat/gemini-api-key-2YncKU",
     "Name": "simplechat/gemini-api-key",
     "DeletionDate": "2026-12-04T02:37:07.595000+00:00"
     }