# Description
- AWSアカウントを跨いでイベント情報を取得する方法を説明する
- 送信側S3バケットの["ObjectCreated", "ObjectDeleted"]をトリガーに、イベントバス経由でイベント受信側のECS　taskにbucketname,　s3keyを連携する
- 連携方法は環境変数とする

# 受信側
## 環境変数を出力するだけのDockerimageをECSにpushしておく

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

