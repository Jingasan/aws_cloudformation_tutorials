# S3 バケット

`s3-bucket.yaml` は、S3 バケット `aws-cloudformation-tutorials-bucket` を作成するテンプレートです。

- 暗号化（SSE-S3）
- バージョニング
- パブリックアクセスの遮断
- HTTPS 以外のアクセスの拒否

コマンドはリポジトリの最上位のディレクトリで実行します。
AWS のプロファイルを指定するときは、各コマンドに `--profile <プロファイル名>` を付けます。
リージョンは、プロファイルの既定のリージョンになります。変えるときは `--region <リージョン>` を付けます。

## 検証

```
aws cloudformation validate-template --template-body file://s3/s3-bucket.yaml
```

## スタックの作成（バケットの作成）

1. スタックを作成する。完了するまでコマンドは終わらない

   ```
   aws cloudformation deploy --template-file s3/s3-bucket.yaml --stack-name aws-cloudformation-tutorials-s3
   ```

2. 作成されたバケットの名前と ARN を確かめる

   ```
   aws cloudformation describe-stacks --stack-name aws-cloudformation-tutorials-s3 --query "Stacks[0].Outputs" --output table
   ```

テンプレートを変えたあとも、1. と同じコマンドでスタックを更新できます。
`deploy` は作成と更新のコマンドで、スタックの削除はできません。

作成に失敗してロールバックしたスタックは、`ROLLBACK_COMPLETE` の状態で残ります。
このスタックは削除するまで残り、同じ名前では作り直せません。
「スタックの削除」の 2. と 3. で削除してから、作成をやり直してください。

## スタックの削除（バケットの削除）

リソースはスタックを経由して削除します。
バケットをコンソールなどで直接消すと、スタックが残り、テンプレートと実際のリソースがずれます。

1. バケットを空にする（下の「バケットを空にする」を参照）
2. スタックを削除する

   ```
   aws cloudformation delete-stack --stack-name aws-cloudformation-tutorials-s3
   ```

3. 削除の完了を待つ。失敗したときはエラーで終わる

   ```
   aws cloudformation wait stack-delete-complete --stack-name aws-cloudformation-tutorials-s3
   ```

スタックの削除が `DELETE_FAILED` になったときは、バケットを空にしてから、2. からやり直してください。

### 削除したスタックの記録

削除したスタックは、状態が `DELETE_COMPLETE` の記録として 90 日間残ります。

- コンソールでは、スタックの一覧のフィルターで「削除済み」を選ぶと見える。CLI では次のコマンドで見える

  ```
  aws cloudformation list-stacks --stack-status-filter DELETE_COMPLETE
  ```

- 90 日の間は、そのスタックのテンプレート（`get-template`）とリソースの一覧（`describe-stack-resources`）も取得できる
- 記録だけを手で消す方法は無い。90 日を過ぎると自動で見えなくなる
- 記録が残っていても料金はかからない。同じ名前でスタックを作り直せる

スタックの作成・削除の操作（`CreateStack`・`DeleteStack` 等）は、CloudTrail にも記録されます。
こちらはアカウントの操作を監査するための記録で、CloudFormation の一覧とは別のものです。

### 記録に残るシークレット

削除したスタックからも、90 日間はテンプレートを取得できます。
テンプレートやパラメータにシークレット（パスワード・API キー等）を書くと、その間も読める状態で残ります。

| 書き方 | 残るか |
|---|---|
| テンプレートにシークレットを直接書く | 残る。テンプレートの本文がそのまま保存される |
| `NoEcho: true` のパラメータで渡す | スタックやイベントの表示では `*****` に隠れる。ただし `Outputs`・テンプレートの `Metadata`・リソースの `Metadata` 属性に入れた値は隠れない |
| `NoEcho` のパラメータを、リソースの識別子になるプロパティ（`BucketName` 等）に使う | 平文のまま、リソースの ID に入ることがある |
| 動的参照（`{{resolve:secretsmanager:...}}`・`{{resolve:ssm-secure:...}}`） | 残らない。CloudFormation は値を取り出してリソースに渡すだけで、保存しない |

シークレットは Secrets Manager か SSM Parameter Store（SecureString）に置き、テンプレートからは動的参照で指してください。
`s3-bucket.yaml` には、シークレットはありません。

### バケットを空にする

CloudFormation は、空でない S3 バケットを削除できません。
バケットにオブジェクトが残っていると、スタックの削除は失敗します（`DELETE_FAILED`）。
バケットを置き換える更新も同じです。

このバケットはバージョニングが有効です。
現行のオブジェクトだけでなく、旧バージョンのオブジェクトと削除マーカーも消す必要があります。
`aws s3 rm --recursive` では旧バージョンが残るので、空になりません。

S3 コンソールの「空にする」は、旧バージョンと削除マーカーも含めて消します。

1. [S3 コンソール](https://console.aws.amazon.com/s3/)の「バケット」で、`aws-cloudformation-tutorials-bucket` を選ぶ
2. 「空にする」を選ぶ
3. 確認の欄に、画面に示された文言（英語の表示では `permanently delete`）を入力し、「空にする」を選ぶ
