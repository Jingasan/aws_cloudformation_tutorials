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
