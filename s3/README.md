# S3 バケット

`s3-bucket.yaml` は、S3 バケット `aws-cloudformation-tutorials-bucket` を作成するテンプレートです。

- 暗号化（SSE-S3）
- バージョニング
- パブリックアクセスの遮断
- HTTPS 以外のアクセスの拒否

## 検証

```
aws cloudformation validate-template --template-body file://s3/s3-bucket.yaml
```

## スタックを削除する前にバケットを空にする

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
4. 完了したら、スタックを削除する

スタックの削除が `DELETE_FAILED` になったときは、上の手順でバケットを空にしてから、もう一度削除してください。
