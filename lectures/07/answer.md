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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E2ENX90JQKHSC4`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T04:51:44.222000+00:00 2026/12/05/[$LATEST]596de1a353994cdea4d3ff8787b4f88d Using model: us.amazon.nova-lite-v1:0
2026-12-05T04:51:45.349000+00:00 2026/12/05/[$LATEST]596de1a353994cdea4d3ff8787b4f88d Bedrock response: {"output": {"message": {"content": [{"text": "日本で一番高い山は富士山です。富士山の標高は約3,776メートルです。富士山は日本を象徴する山の一つであり、その美しい姿と自然の力の象徴として多くの人々に親しまれています。ただし、富士山の標高は常に変化する可能性があり、正確な数値は時とともに変わる可能性があります。最新の情報を得るには、日本の気象庁や環境省などの公式サイトを参照することをお勧めします。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 13, "outputTokens": 112, "totalTokens": 125, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T04:51:45.361000+00:00 2026/12/05/[$LATEST]596de1a353994cdea4d3ff8787b4f88d REPORT RequestId: afad7404-c7c6-4eed-8c70-f9d1890ab93f	Duration: 3001.33 ms	Billed Duration: 3349 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 346.97 ms
```

- 気づき・疑問：
  - 「富士山、約3,776メートル」は正しかったが、「気象庁や環境省のサイトを参照」は誤りだった（正しくは国土地理院）
  - 正しい答えのあとに誤りが付け足されると気づきにくい

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2
- やったこと：
  - 基礎：動作・公開範囲・構成を確かめ、推論の月額を試算した
  - 実装：system の指示で回答を短くし、前後を比べてから戻した
  - 発展1：接続先を Gemini API に変え、動作を確かめてから戻した
  - 発展2：エイリアスで Blue/Green にし、自分で（2-1）と AI に任せて（2-2）切り替え・切り戻しをした
- AI ツールを使った箇所と、自分で確かめた範囲：
  - Claude Code に、コードと Terraform の変更、plan・apply、ログの集計、answer.md の下書きをさせた。2-2 ではエージェントとして使った
  - apply の前の plan と、ID やメールアドレスが伏せてあることは自分で確かめた。API キーは自分のターミナルで扱い、AI には渡していない
  - 回答の事実確認に Gemini を使った
- 気づき・疑問：
  - エラーや応答時間だけでは回答の問題（誤り・途中で切れる）は分からず、ログの本文や `stopReason` を見て初めて分かった

### 基礎 の記録

- 動作：
  - 「日本で一番高い山と、その標高を教えて」に回答が返った
  - モデルは `us.amazon.nova-lite-v1:0`、入力 13・出力 112 トークン、実行時間 約 3 秒
- 公開範囲：
  - 画面の URL は誰でも開けるが、ログインしないとログイン画面しか使えない
  - S3 は直接開けない（403）
    - CloudFront からだけ読める
  - API はログインしないと 401
    - サインアップはできず、ログインできるのは `allowed_emails` のアドレスだけ
- 構成（`terraform state list` の 36 リソース）：
  - 画面の配信：CloudFront
  - 画面ファイル：S3
  - 認証：Cognito
  - API の入口：API Gateway
  - 処理：Lambda
  - 回答の生成：Bedrock
  - ログ：CloudWatch Logs
- 月額試算：
  - 前提：100 人 × 1 日 10 回 × 20 日 = 20,000 回
  - 1 回のトークン数：
    - 一般的な質問（コードの書き方、メールの文面など）を 5 つ送ると、出力は平均 約 420 トークンだった
    - 1 つの会話で 3 往復するとして、前のやり取りも入力に入るので、入力は平均 約 450 トークンとした
  - 単価（Nova Lite）：入力 $0.06・出力 $0.24（100 万トークンあたり）
  - 推論の月額：20,000 ×（450 × $0.06 ＋ 420 × $0.24）÷ 100 万 ＝ 約 $2.6。約 8 割が出力の分
    - ほかのサービスの料金は含めていない
  - 富士山の質問（入力 13・出力 112）で計算すると約 $0.55 だったので、質問の種類と会話の長さで 5 倍近く変わる
- 気づき・疑問：
  - 費用を下げるには、出力を短くするのがいちばん効く
  - このアプリは毎回それまでの会話を全部送るので、会話が長くなるほど入力が増える。履歴を何往復まで送るかも費用に効きそう

### 実装 の記録

- 変更したところと理由：
  - `index.py` に「聞かれたことだけを 2 文以内で答える」という system の指示を足した
    - 基礎で、回答の多くが聞いていない補足が追加され、誤りもあったため
- plan の差分（最後の行と、変わるリソース）：
  - `Plan: 0 to add, 1 to change, 0 to destroy.`
    - `aws_lambda_function.chat` の `source_code_hash` が変わった
- 変更の前後の結果（同じ質問での違い）：
  - 補足がなくなった
  - 富士山の質問では、出力が 112 → 23 トークンになった。入力は指示の分 13 → 47 に増えた
  - 基礎と同じ方法で見積もり直すと、指示の分が増えても、履歴の回答が短くなるので減る
    - 出力は平均 約 420 → 約 30 トークン、入力は平均 約 450 → 約 95 トークン
    - 推論の月額は約 $2.6 → 約 $0.25
- 戻し方と、戻した結果：
  - `git restore` で戻し、plan（`0 to add, 1 to change, 0 to destroy`）を確かめて apply した
  - 戻したあとの回答は 189 トークンで、「最高峰は槍ヶ岳」という誤りも出た

### 発展1 の記録

- 接続先と、使ったモデル：
  - Gemini API、`gemini-3.5-flash-lite`
- API の仕様（認証・リクエストとレスポンスの形）：
  - 認証は IAM ではなく、ヘッダーに API キーを入れる
  - 形は Bedrock と似ているが、名前が違う（`messages` → `contents`、役割 `assistant` → `model`、トークン数は `usageMetadata`）
- API キーの渡し方：
  - AWS CLI で Secrets Manager に保存し、Lambda にはシークレットの場所（ARN）だけを渡した
  - Terraform を通さないので、キーは state に残らない
- 観測した失敗と、その原因・修正の根拠：
  - Lambda からの呼び出しでは失敗しなかった
  - curl で試したとき、応答に Bedrock にはない項目（`thoughtSignature`）が付いていた。回答の取り出し方を、それに合わせて直した
  - シークレットを作る前に確かめると「見つからない」と返った。Terraform はシークレットを名前で探すので、先に作っておく必要がある
- 動作の結果（Lambda のログなど）：
  - 補足なしで「富士山、3,776メートル」と正しく答えた
  - 出力は 31 トークン（Nova Lite は 112）
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  - `Plan: 0 to add, 1 to change, 1 to destroy.`
  - ログの `Using model:` は `us.amazon.nova-lite-v1:0` に戻った
  - シークレットは残っているので、片付けで消す

### 発展2 の記録

- 2-1 判断の基準（Green を出す前に決めたもの）：
  - エラー 0 件、応答時間が Blue の 2 倍以下、回答が質問に沿っている。Green が 3 回未満なら追加で 30 回呼ぶ
- 2-1 Green の変更：
  - `model_id` を `us.amazon.nova-micro-v1:0` にした
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.`
  - カナリア：`Plan: 0 to add, 2 to change, 0 to destroy.`
  - 切り替え：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - 切り戻し：`Plan: 0 to add, 1 to change, 0 to destroy.`
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
  - `Hello` を 30 回：Blue 26 回・Green 4 回。エラーは 0 件、Green のほうが速かった
  - 富士山の質問を 30 回：Blue 26 回・Green 4 回
    - Green は核心は正しいが、「3,776.24 m」「世界で 30 番目に高い山」など細かい誤りを追加した
    - Blue も 1 回「最高峰は御嶽山」と誤った
- 2-1 切り替えたか、切り戻したか、その理由：
  - 基準をすべて満たしたので切り替えた
    - 基準に「回答の正しさ」を入れていなかった。結果を見てから基準を変えるのは避け、基準どおりにした
- 2-1 切り戻しにかかった時間：
  - apply で約 9 秒（CLI で直接変えると約 1 秒）
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  - CLI で `live` をバージョン 2 に向けると、plan に `function_version = "2" -> "1"` のずれが出た
  - 実物をコードに合わせた（apply でバージョン 1 に戻した）
    - コードを正にしておけば履歴で追えるため
    - 本当の緊急時の CLI 変更なら、逆にコードを合わせるべきだと思う
- 2-2 使った AI と、指示（貼り付け）：
  - Claude Code（2-1 と同じ会話）。problem.md の指示の例の Green・基準・ルールをそのまま使った

```text
Green の変更：index.py の maxTokens を 16 にする
判断の基準：エラーが 0 件、応答時間が Blue の 2 倍を超えない、ログの stopReason が max_tokens でない
ルール：3 か所（apply の前・カナリアのあと・切り替えの前）で止めて報告し、承認を待つ。承認した plan だけを apply し、-auto-approve は使わない。destroy や state の操作はしない。ID は報告に書かない
```

- 2-2 ① デプロイの報告と、自分の判断：
  - AI は実行先と plan（`0 to add, 2 to change, 0 to destroy`、削除なし）を報告した
  - plan を見て承認した
- 2-2 ② カナリアの状況の報告と、自分の判断：
  - Blue 24 回・Green 6 回、エラー 0 件
    - Green は 6 回とも `stopReason` が `max_tokens` で、回答が途中で切れていた
  - AI は切り戻しを提案した。回答が切れていることを自分でも確かめて承認した
- 2-2 ③ 切り替えの報告と、自分の判断：
  - AI は振り分けを外す plan（`0 to add, 1 to change, 0 to destroy`）を報告した
  - 承認して apply し、30 回ともバージョン 1 に戻ったことを確かめて完了とした
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - ルール違反はなかった
  - AI は 2-1 の流れを知っていたので、最初から `stopReason` を見ていた。何も知らない AI だと、エラーと応答時間だけを見て切り替えを提案したかもしれない
  - 2-1 は基準に正しさがなく迷ったが、2-2 は `stopReason` で機械的に判断できた

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：
  - `Apply complete! Resources: 0 added, 0 changed, 37 destroyed.`
  - plan を保存してから適用したため。エイリアスの分 36 より 1 つ多い
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
  - スクリプトが Mac の古い bash でエラーになったので、同じ手順を手で行って `simplechat-tfstate-<ACCOUNT_ID>-us-east-1` を削除した
  - Gemini 用のシークレットも削除し、リソースが残っていないことを確かめた
