# CLAUDE.md

このリポジトリは [digital-go-jp/genai-ai-api](https://github.com/digital-go-jp/genai-ai-api)（源内 AI アプリ）の fork です。

## このリポジトリについて

- 源内 Web（[zenzenokay/genai-web](https://github.com/zenzenokay/genai-web)）から呼び出す「行政実務用 AI アプリ」を、クラウドごとに独立して置いたもの。源内 Web には、源内 Web の画面から API エンドポイントと API キーを登録して使う。
- この fork で使うのは AWS 用の `aws/query-expansion-rag`（クエリ拡張 RAG）だけ。`azure/` と `google-cloud/` は使わない。
- `aws/query-expansion-rag` の仕組み：API Gateway（`x-api-key` で認証、WAF で IP 制限）→ Lambda（Python）→ Bedrock（クエリ拡張・回答生成）と Bedrock Knowledge Base（S3 に置いた文書を検索）。
- 検索の仕組み（ベクトルストア）は S3 Vectors（`parameter.ts` の `qeRagAppNamesWithS3Vectors`）を使う。本家のコードにある正式な選択肢。OpenSearch Serverless（`qeRagAppNames` / `qeRagAppNamesWithSharedCmek`）は、使っていなくても時間で課金されるため使わない。
- 手順の正本は `aws/query-expansion-rag/README.md` と、genai-web の `docs/AIアプリ登録手順書.md`（2.2 AWS の場合）。
- Knowledge Base に入れる文書（アプリ名 `qerag`）は、非公開のリポジトリ [zenzenokay/school-rag-docs](https://github.com/zenzenokay/school-rag-docs) で管理する。文書の作り方、S3 のデータソースバケット（`docs/` の下）への置き方、Knowledge Base の同期は、そちらの `CLAUDE.md` と `README.md` に従う。このリポジトリには文書を置かない。

## 返答のしかた

- 返答は日本語で行う。
- ユーザーは初心者なので、各手順の意味と理由を説明してから実行する。
- より良い方法があれば提案する。

## 大方針

- 既存の部品を次の順で使う。
  1. 源内が想定している運用（各フォルダの README、genai-web の `docs/` の手順と `*.example` のファイルなど）
  2. GitHub の機能（Actions、Secrets、Sync fork など）
- 自作のワークフローやスクリプトは最後の手段とする。提案するときは、なぜ公式の方法にないのか（公式の方法では足りない理由）を説明する。

## セキュリティ

- IP アドレス・メールのドメイン・AWS の ARN などの機密情報はリポジトリに書かない。GitHub Secrets に置く。
- セキュリティの基準は AWS の「Top 10 security items to improve in your AWS account」とする。
- 本物の校務データを源内に入力しない。Knowledge Base に入れる文書も、公開されている資料やサンプルだけにする。
- この API のホスト名（`<API ID>.execute-api.ap-northeast-1.amazonaws.com`）は公開してよい（API キーと WAF で守られているため）。genai-web の `exAppInvokableHostnames` にそのまま書いてよい。API キーの値は機密情報として扱い、どこにも書かない。

## AWS の操作

- Claude が行う AWS の操作は GitHub Actions（OIDC）だけ。ローカルや他の手段から直接操作しない。
- このリポジトリには本家のデプロイ用ワークフローがない（本家の README はローカルから `cdk deploy` する手順）。そのため、genai-web の `.github/genai-deploy.yaml.example` をもとに、変更を最小限にしたワークフローを `.github/workflows/` に置く。
- デプロイ先は東京リージョン（ap-northeast-1、コードで固定）。
- 環境のキーは genai-web に合わせて `-selfHostingDev` とし、`parameter.ts` の `deploy_envs` に追加する。本家の `-dev` は送信元 IP を `0.0.0.0/0` で上書きしてしまうため使わない（`deploy_envs` の値は `-c` で渡した値より優先される）。IP 範囲は `-selfHostingDev` には書かず、GitHub Secrets から `-c` で渡す。
- この API はつけっぱなしにする（Destroy しない）。S3 Vectors 方式では、置いておくだけでかかるのは WAF と KMS キーだけで、月 10 ドル弱の見込み。消さなければエンドポイントも変わらない。
- 費用のかかる源内 Web（genai-web）だけを、使うときにデプロイし、使い終わったら Destroy する。
- マネジメントコンソールでの作業（API キーの値の確認、文書のアップロードと Knowledge Base の同期、KMS キーの削除予約）はユーザーが行う。Claude は手順を案内するだけで、自分では操作しない。
- この API を Destroy した場合は、KMS キーが「有効」のまま残る（本家の仕様：RemovalPolicy.RETAIN。すべて東京リージョン）。Claude は操作せず、説明が `Encryption key for <アプリ名> S3 Vectors RAG application data stores ...` の鍵をコンソールで削除予約するよう、ユーザーにリマインドだけする。

## 源内 Web とのつなぎ方

- 源内 Web 側：genai-web の `self-hosting-dev.ts` の `exAppInvokableHostnames` に、この API のホスト名を完全一致で書く（`*.execute-api....amazonaws.com` でまとめて許可しない）。変えたら源内 Web を再デプロイする。
- この API 側：WAF の許可 IP に、源内 Web の外部アプリ用 IP アドレス（`InvokeExAppVpc` の NAT の EIP、2つ）を入れる。
- 源内 Web をデプロイするたびに、外部アプリ用 IP アドレスが変わる。源内 Web をデプロイしたら、この API の WAF の許可 IP（GitHub Secrets）を新しい IP に更新し、この API を再デプロイする。Claude はこの作業をユーザーにリマインドする。
- この API を Destroy して作り直した場合は、エンドポイントが変わる。genai-web の `exAppInvokableHostnames` と、源内 Web に登録した AI アプリの設定も直す。

## 本家の更新の取り込み

- 本家の更新は GitHub の Sync fork で取り込む。
- fork 側で依存パッケージを独自に更新しない。

## fork 側で変更してよいファイル

次のファイルだけを変更する。それ以外は本家のままにして、Sync fork で衝突しないようにする。

- `aws/query-expansion-rag/parameter.ts`（`deploy_envs` に `-selfHostingDev` を足すだけ）
- `aws/query-expansion-rag/config/apps/` の fork 独自の `.toml`（新しく作るファイルだけ。本家の `qerag.toml` は変えない）
- `.github/workflows/`
- `CLAUDE.md`

### 例外：`aws/query-expansion-rag/lib/switch-role-stack.ts`

- 本家のコードは、スイッチロールの信頼先を「東京リージョンの IAM Identity Center（SSO）のロール」（`role/aws-reserved/sso.amazonaws.com/ap-northeast-1/<ロール名>`）に固定している。
- この組織の IAM Identity Center は us-east-1 にあり、us-east-1 の SSO ロールの ARN にはリージョンが入らない。そのため、どのロール名を渡しても `Invalid principal in policy` でデプロイが失敗する。Identity Center を東京で作り直すと、今のユーザー・許可セット・割り当てがすべて消えるため採らない。
- そこで、信頼先を `new iam.AccountRootPrincipal()`（このアカウント内で `sts:AssumeRole` を許可されたプリンシパル）に変えた。変更は `// [fork]` のコメントを付けた1か所だけ。
- Sync fork でこのファイルが衝突したら、本家の変更を取り込んだうえで、この1か所を同じように直し直す。本家が SSO のリージョンを指定できるようにしたら、この例外をやめて本家のコードに戻す。
- 本家のテスト `test/unit/switch-role-stack.test.ts` は SSO ロールの信頼先を前提にしているので、この変更で一部が失敗する。テストは本家のままにする。

### 例外：`aws/query-expansion-rag/lib/rag-s3vectors-kb-stack.ts`

- 本家のコードは、Knowledge Base のロールに S3 Vectors の `PutVectors`・`QueryVectors`・`GetVectors` だけを許可し、`DeleteVectors` を許可していない。
- そのため、データソースの文書を差し替えたり消したりして同期すると、Knowledge Base が古いベクトルを消せず、`s3vectors:DeleteVectors` の 403 エラーで同期が失敗する（最初の同期のように追加だけなら成功する）。
- そこで、許可の一覧に `'s3vectors:DeleteVectors'` を足した。変更は `// [fork]` のコメントを付けた1か所だけ。
- Sync fork でこのファイルが衝突したら、本家の変更を取り込んだうえで、この1か所を同じように直し直す。本家が `DeleteVectors` を許可したら、この例外をやめて本家のコードに戻す。
