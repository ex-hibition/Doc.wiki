# Description
- AWSアカウントを跨いでイベント情報を取得する方法を説明する
- 送信側S3バケットの `["ObjectCreated", "ObjectDeleted"]` をトリガーに、イベントバス経由でイベント受信側のECS taskにbucketname, s3keyを連携する
- 連携方法は環境変数とする

# 参考
- https://www.linkedin.com/pulse/passing-event-data-aws-ecs-task-roshan-shetty

# 受信側
## 環境変数を出力するだけのDockerimageをECRにpushしておく

```dockerfile
FROM busybox

ENV EVENTNAME="default event name from Dockerfile."
ENTRYPOINT [ "env" ]
```
## ECSクラスター,VPCなど最低限の環境を作成しておく
- 省略
- ECSでtaskが実行できることを確認しておく

## EventBridgeでRuleを作成する
- 最初にマネコンから手作業で作成すると楽できる
- InputInputTransformerはマネコンから設定できないのでCLIで設定する
```json
aws events put-targets --rule trigger-esc-task-test \
--targets '[
  {
    "Id": "xxx",
    "Arn": "arn:aws:ecs:ap-northeast-1:xxxxxxxxxxxx:cluster/test-eventbridge",
    "RoleArn": "arn:aws:iam::xxxxxxxxxxxx:role/service-role/Amazon_EventBridge_Invoke_ECS_test-eventbridge",
    "EcsParameters": {
      "TaskDefinitionArn": "arn:aws:ecs:ap-northeast-1:xxxxxxxxxxxx:task-definition/test-eventbridge",
      "TaskCount": 1,
      "LaunchType": "FARGATE",
      "NetworkConfiguration": {
        "awsvpcConfiguration": {
          "Subnets": [
            "subnet-xxxx1",
            "subnet-xxxx2"
          ],
          "SecurityGroups": [
            "sg-xxxx1"
          ],
          "AssignPublicIp": "ENABLED"
        }
      }
    },
    "InputTransformer": {
      "InputPathsMap": {
        "bucketname": "$.detail.bucket.name",
        "keyname": "$.detail.object.key"
      },
            "InputTemplate": "{\"containerOverrides\": [{\"name\":\"test_eventbridge\",\"environment\":[{\"name\":\"BUCKET_NAME\",\"value\":<bucketname>},{\"name\":\"KEY_NAME\",\"value\":<keyname>}]}]}"
    }
  }
]'
```

## defaultイベントバスに対して送信側アカウントからのアクセスを許可する
- マネコンから設定するとテンプレートがあるので楽

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "allow_account_to_put_events",
    "Effect": "Allow",
    "Principal": {
      "AWS": "arn:aws:iam::yyyyyyyyyyyy:root"
    },
    "Action": "events:PutEvents",
    "Resource": "arn:aws:events:ap-northeast-1:xxxxxxxxxxxx:event-bus/default"
  }]
}
```

# 送信側
## S3バケットを作成
- EventBridge通知をOnにする

## EventBridgeでRuleを作成
- マネコンから作成

### イベントパターン
```json
{
  "source": ["aws.s3"],
  "detail-type": ["Object Created", "Object Deleted"],
  "detail": {
    "bucket": {
      "name": ["test-eventbridge-cross-account"]
    }
  }
}
```

### ターゲット
- `別のアカウントまたはリージョンのイベントバス` を選択し、受信側のdefault event busのARNを指定する

# 確認
- 送信側のS3に適当なファイルをputする
- 受信側のRuleがトリガーされECS taskが実行、環境変数で送信側のbucket name, s3 keyが確認できる

```
BUCKET_NAME=test-eventbridge-cross-account
KEY_NAME=test-event-trigger-cross-account.txt
```