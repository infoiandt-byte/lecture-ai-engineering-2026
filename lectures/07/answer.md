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

- STEP 4 の apply の最後の行：
website_bucket_name = "simplechat-web-461dbba9fa80b5b40c5195e16d"
- STEP 4 の `cloudfront_distribution_id`："E22ZMG01CNNISX"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
api_endpoint)" \
  -H 'Content-Type: application/json' \
  -d '{"message":"hello","conversationHistory":[]}'
HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T15:27:55.651000+00:00 2026/12/05/[$LATEST]ea1ed0e17ecf46e485a5adb57e2a2bc9 Using model: us.amazon.nova-lite-v1:0
2026-12-05T15:27:56.391000+00:00 2026/12/05/[$LATEST]ea1ed0e17ecf46e485a5adb57e2a2bc9 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問があれば遠慮なくどうぞ。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 23, "totalTokens": 25, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T15:27:56.393000+00:00 2026/12/05/[$LATEST]ea1ed0e17ecf46e485a5adb57e2a2bc9 REPORT RequestId: d7f5e0ce-87f5-48d8-ac20-a78b661bb197    Duration: 2534.53 ms       Billed Duration: 2818 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 282.68 ms
2026-12-05T15:28:52.194000+00:00 2026/12/05/[$LATEST]ea1ed0e17ecf46e485a5adb57e2a2bc9 Using model: us.amazon.nova-lite-v1:0
2026-12-05T15:28:55.154000+00:00 2026/12/05/[$LATEST]ea1ed0e17ecf46e485a5adb57e2a2bc9 Bedrock response: {"output": {"message": {"content": [{"text": "マイクロサービス・コンテナ・プラットフォーム（MCP）は、API 管理において多くの利点を提供します。以下に主な利点をいくつか挙げます：\n\n1. **スケーラビリティ**:\n   - MCP はマイクロサービスアーキテクチャをサポートしており、個々のサービスを独立してスケールできます。これにより、特定の API が高い負荷を受けた場合でも、他のサービスに影響を与えることなく対応できます。\n\n2. **柔軟性と分離**:\n   - マイクロサービスの各部分が独立して開発、デプロイ、スケールできるため、API の変更や更新が他のサービスに影響を与えにくくなります。これにより、開発プロセスがより柔軟になり、迅速なイテレーションが可能になります。\n\n3. **自動化されたデプロイメント**:\n   - コンテナ技術を使用することで、CI/CD パイプラインを自動化し、コードの変更が迅速かつ安全にデプロイできます。これにより、API の更新や新機能のリリースが素早く行えます。\n\n4. **一貫性のある開発環境**:\n   - コンテナは開発環境、テスト環境、本番環境を一貫させることで、開発者が同じ環境で作業できるため、環境依存性の問題を軽減します。これにより、API の挙動が予測可能になり、開発と運用のギャップを縮めます。\n\n5. **リソースの効率的な利用**:\n   - コンテナは軽量で、必要なリソースのみを消費するため、サーバーリソースの利用効率が高まります。これにより、コストを削減し、より多くの API をより少ないリソースで運用できます。\n\n6. **冗長性と復元力**:\n   - MCP は自動的にサービスをスケールし、不具合が発生した場合に自動で再起動したり、バックアップから復元したりすることができます。これにより、サービスの中断を最小限に抑え、サービスの可用性を高めます。\n\n7. **セキュリティと分離**:\n   - 各マイクロサービスを個別のコンテナで実行することで、セキュリティ境界を明確にし、API へのアクセスを制御しやすくなります。これにより"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 40, "outputTokens": 512, "totalTokens": 552, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T15:28:55.173000+00:00 2026/12/05/[$LATEST]ea1ed0e17ecf46e485a5adb57e2a2bc9 REPORT RequestId: 172a7f05-b253-481a-9584-6fbe7f6d3848    Duration: 2979.27 ms       Billed Duration: 2980 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-05T15:29:40.879000+00:00 2026/12/05/[$LATEST]ea1ed0e17ecf46e485a5adb57e2a2bc9 Using model: us.amazon.nova-lite-v1:0
2026-12-05T15:29:43.360000+00:00 2026/12/05/[$LATEST]ea1ed0e17ecf46e485a5adb57e2a2bc9 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありません、LLM（Large Language Model）における MCP（マイクロサービス・コンテナ・プラットフォーム）の利点についてお話しします。\n\nLLM のコンテナ化とマイクロサービス化は、以下の点で利点があります：\n\n1. **スケーラビリティ**:\n   - 個々の LLM コンポーネントを独立したコンテナとして管理することで、特定のコンポーネントへの負荷増加に対応しやすくなります。これにより、需要の高い API に対してのみリソースを割り当て、効率的にスケールできます。\n\n2. **柔軟なデプロイメント**:\n   - 各 LLM コンポーネントを独立したコンテナとして管理することで、コード変更やバージョンアップデートを個別に行うことができます。これにより、一部のコンポーネントのみを更新し、全体的なダウンタイムを最小限に抑えられます。\n\n3. **高可用性と冗長性**:\n   - コンテナ化された LLM サービスは自動的にスケーリングと再起動を行えるため、システムの冗長性を確保し、サービスの中断を最小限に抑えることができます。\n\n4. **開発と運用の分離**:\n   - マイクロサービスアーキテクチャにより、開発チームと運用チームが異なるサービスに集中できます。これにより、開発プロセスが迅速になり、運用中のサービスへの影響を最小限に抑えられます。\n\n5. **一貫性のある開発環境**:\n   - コンテナ技術を使用することで、開発環境と本番環境の一貫性が保たれます。これにより、環境依存性の問題を軽減し、開発と運用のギャップを縮めることができます。\n\n6. **自動化されたデプロイメントとCI/CD**:\n   - コンテナ化された LLM サービスは自動化されたデプロイメントパイプラインと CI/CD プロセスをサポートし、コードの変更が迅速かつ安全にデプロイできます。\n\n7. **効率的なリソース利用**:\n   - コンテナは必要なリソースのみを消費するため、サーバーリソースの利用効率が高まります。これにより、コストを削減し、より多くのサービスをより"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 567, "outputTokens": 512, "totalTokens": 1079, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T15:29:43.373000+00:00 2026/12/05/[$LATEST]ea1ed0e17ecf46e485a5adb57e2a2bc9 REPORT RequestId: 09c37096-2033-43d6-9540-020190600ce2    Duration: 2493.73 ms       Billed Duration: 2494 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-05T15:30:07.771000+00:00 2026/12/05/[$LATEST]ea1ed0e17ecf46e485a5adb57e2a2bc9 Using model: us.amazon.nova-lite-v1:0
2026-12-05T15:30:10.943000+00:00 2026/12/05/[$LATEST]ea1ed0e17ecf46e485a5adb57e2a2bc9 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありません、MCP の正確な解釈が難しいため、Model Context Protocol についての情報を提供します。Model Context Protocol は、モデルのコンテキストや状態を管理し、異なるコンテキスト間でのモデルの振る舞いを調整するためのプロトコルです。以下に Model Context Protocol の主な利点を挙げます：\n\n1. **コンテキスト管理**:\n   - Model Context Protocol は、モデルが異なる状況やタスクに適応できるように、モデルのコンテキストを効果的に管理します。これにより、モデルが異なるタスクや状況に適切に対応できるようになります。\n\n2. **動的なアダプテーション**:\n   - モデルは、コンテキストに基づいて動的に振る舞いを調整できます。これにより、モデルがユーザーのニーズや状況に応じて適切な出力を生成することができます。\n\n3. **柔軟なデプロイメント**:\n   - モデルは異なるコンテキストで独立してデプロイできるため、特定の状況に特化したモデルを作成し、柔軟に運用することができます。\n\n4. **一貫性のあるモデル振る舞い**:\n   - モデルのコンテキストを明確に管理することで、モデルの振る舞いが一貫性を保たれ、ユーザーが期待する動作を示すことができます。\n\n5. **エラーの軽減**:\n   - コンテキストに基づいた適切な振る舞いにより、誤った出力や不適切な応答を軽減できます。これにより、ユーザー体験が向上します。\n\n6. **拡張性**:\n   - Model Context Protocol は、新しいコンテキストやタスクに容易に拡張できるため、モデルの機能を継続的に拡張し、より多くの状況に対応できます。\n\n7. **セキュリティとプライバシー**:\n   - コンテキストに基づいてアクセス制御やデータ処理を行うことで、セキュリティとプライバシーを強化できます。これにより、特定のコンテキストでのみ特定のデータや機能が利用可能になります。\n\nこれらの利点により、Model Context Protocol は、モデルが異なる状況やタスクに適応し、ユーザーのニーズに応じて適切な出力を生成する上で重要な"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 1088, "outputTokens": 512, "totalTokens": 1600, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T15:30:10.952000+00:00 2026/12/05/[$LATEST]ea1ed0e17ecf46e485a5adb57e2a2bc9 REPORT RequestId: d47bddb7-6d56-47e4-988e-22fa95cafc2b    Duration: 3188.72 ms       Billed Duration: 3189 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-05T15:30:41.704000+00:00 2026/12/05/[$LATEST]ea1ed0e17ecf46e485a5adb57e2a2bc9 Using model: us.amazon.nova-lite-v1:0
2026-12-05T15:30:44.361000+00:00 2026/12/05/[$LATEST]ea1ed0e17ecf46e485a5adb57e2a2bc9 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありません、途中で回答が切れてしまいました。Model Context Protocol に関する利点をさらに詳しく説明します。\n\n8. **効率的なリソース利用**:\n   - モデルは特定のコンテキストにのみリソースを割り当てることができ、不要なリソースの消費を最小限に抑えることができます。これにより、システム全体の効率が向上します。\n\n9. **高可用性**:\n   - モデルのコンテキストを効果的に管理することで、モデルが異なる状況やタスクに対応できるため、システムの可用性が向上します。これにより、ユーザーが常に適切なサービスを受けられるようになります。\n\n10. **自動化されたコンテキスト切り替え**:\n    - Model Context Protocol は、ユーザーのアクションや状況に基づいて自動的にコンテキストを切り替えることができます。これにより、ユーザー体験がシームレスになり、ユーザーが意図した通りの応答を受け取ることができます。\n\n11. **カスタマイズ性**:\n    - モデルは特定のコンテキストに対してカスタマイズされた振る舞いを持つことができるため、ユーザーのニーズや要求に応じて適切な応答を提供できます。これにより、ユーザー満足度が向上します。\n\n12. **インテグレーションの容易さ**:\n    - Model Context Protocol は、異なるシステムやサービスと簡単に統合できるため、異なるコンテキストやタスクに対応するモデルの開発が容易になります。\n\nこれらの利点により、Model Context Protocol はモデルのコンテキストを効果的に管理し、ユーザーのニーズや状況に応じて適切な応答を生成する上で重要な役割を果たします。生成トークンの上限は、モデルの種類やその実装に依存します。一般的に、大規模な言語モデル（LLM）は、生成トークンの長さに関して一定の上限を持っています。この上限はモデルアーキテクチャやハードウェアリソースによって異なりますが、通常は数千から数万のトークン程度です。\n\n例えば、特定の LLM モデルが 32,000 トークンの上限を持つ場合、生成されるテキストの長さは約 32,000"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 1625, "outputTokens": 512, "totalTokens": 2137, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T15:30:44.372000+00:00 2026/12/05/[$LATEST]ea1ed0e17ecf46e485a5adb57e2a2bc9 REPORT RequestId: f0f766e2-191e-487b-a0bf
```

- 気づき・疑問：
今回は演習の内容通りに順調にこなすことができたが、
実際の業務ではAWSの周辺の知識が必要と感じた

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作・公開範囲・構成・月額試算
動作：モデルはus.amazon.nova-lite-v1:0
"usage": {"inputTokens": 1625, "outputTokens": 512, "totalTokens": 2137, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
Duration: 2668.78 ms       Billed Duration: 2669 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
公開範囲は自分のみ
構成
terraform state listにより、フロントエンド、認証、API、バックエンドなどの要素の情報が得られた
- AI ツールを使った箇所と、自分で確かめた範囲：
出力情報量が多い箇所の整理にAIツールを活用した
ログの出力にどんな情報が含まれているのか、自分で確かめた
- 気づき・疑問：
simplechatのコーディング実体がシンプル
LLMアプリの要素の各部分をawsが担っているように見えた

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
