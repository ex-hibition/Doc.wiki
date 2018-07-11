# 20180711_Architechting on AWS(2日目)

## 研修概要
- 日時
    - 7/10,11,12 9:30-17:30
- 場所
    - アルコタワー19F
- ポイント
    - 自分のPCもってた方が便利

## 可用性向上
- `あらゆるものは、いつ故障してもおかしくない`

### 高可用性(HA)
- 人の介入なしにアプリケーションのダウンタイムをできる限り最小限に抑える

#### ベストプラクティス
- 単一障害点を排除する
- アプリはRDSのエンドポイントを指定するのでフェイルオーバーを意識しない

#### 要件への対応
- 費用対効果とのバランスを考え設計する
- 目標復旧時間(RTO)
    - どのくらい迅速にシステムが復旧する必要があるか
- 目標復旧時点(RPO)
    -  データの損失はどれくらいの量まで許容できるか

#### 高可用性の要素
- 耐障害性
    - アプリケーションコンポーネントに組み込まれた冗長性
- 復元可能性
    - 災害発生時のサービスの復元に関連するプロセス、ポリシー、手順
- 拡張性
    - 設計変更なしでアプリケーションを拡張する能力
    - ELB, SNSトピック

#### オンプレとAWSのHA
- オンプレ
    - 大きなコストがかかる
- AWS
    - 可用性と復元可能性を拡張するための機能が低コストで用意されている

### ELB(Elastic Load Balancing)

#### 概要
- AWS上のロードバランシングサービス
- ELB自体もスケーラブル
- ELBのアクセスはDNS名(エンドポイント)で指定する
    - エンドポイントからDNSラウンドロビンで各AZ内のELBに振り分け
    - 各AZ内のELBから均等にEC2に振り分け

#### 特徴
- インスタンス間で負荷を分散する
- 異常なインスタンスを認識して対応する
- パブリックまたは内部向けに使用できる
- HTTP, HTTPS, TCP, SSLを使用する
- 各ロードバランサーにパブリックDNS名が与えられる
    - 通常はドメイン名を取得して紐付ける

#### ELBを選択する理由
- クロスゾーン負荷分散
    - サブネット間(AZ間)で分散できる
- スティッキーセッション
    - セッションが生成されたインスタンスにアクセスし続ける
    - SPOFになりうるのでオススメしない

- クラウドデザインパターン
    - マルチロードバランサー

### Elastic IP
- EC2にアタッチできる静的IPアドレス

### Route 53
- DNSサービス
- ヘルスチェックとDNSフェイルオーバー
    - サイトレベルのヘルスチェック
    - ELBはインスタンスレベルのヘルスチェック

### 高可用性のあるシステムを検討するディスカッション
- [draw.io](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Architecting_on_AWS_2day.xml#R7V1tc6M2EP41zFw%2FJANIAvHRTnzpzVw7mWbaa%2FvFg41i08PGg%2BW83K%2BvwBIYSXZILDAXJ19iC%2FH2PLur1e5KtsDV4ukmC1fz39KIJJZrR08WuLZc10HAZ%2F%2FylmfRgoNtyyyLI95WNdzFPwhvtHnrJo7IutaRpmlC41W9cZoul2RKa21hlqWP9W73aVK%2F6yqcEaXhbhomauu3OKLzbSt2%2Far9VxLP5uLOjsffbxJOv8%2BydLPk97NccF%2F8bQ8vQnEt%2FqLreRiljztNYGSBqyxN6fbT4umKJDm4ArbteZ%2F3HC2fOyNL2uQEuD3hIUw2RDxx8Vz0WWBRvA3J%2BzsWGIbZlNPFuALDKFzPy2NrmqXfyVWapFlxKrCLP3bkPk4S0b5Ml%2Bz04SwLo5g9pdScX%2FA2pJRky%2BKqrl1dWVDBUBqqL8rf%2FYFklDztNPEXvyHpgtDsmXXhRzF%2FeS6kiFPyWBHuA2%2FbNt8h2xMdQy5ks%2FLKFdDsA8dajzsyhbttCPdWEHZsuwYxViH2fFsDsW0CYnAeGIM6xq6tguwCDcgQmADZmAHpNcjQOyXIwJi10Frp%2B%2FsjrTRmjwLbgl5G3sWqDfG0NsQA8PgDeAE8hLBD4P0P4EuJD7zugG9X4D%2Bj4Bp5fcXdEaeIWYujMfJIAzyCBpD3Xka%2BNlbO6SIROM%2FDVd5l8TTL52OX4eMaXD7EGd2EyXiVxQ8hJeNpkm4iCfqCEoyAdxj%2F8p4tuCueq2CMXBVi4Ygfg7BqUwb%2FXrCn9RJ2k%2BEkY59mtHzLHdzZq1EJ8Zpkc6g0Qh0m8SyX2ykDjLD2YQ5UzOaZA35gEUdRfpvh4zym5G4VTvN7PjIaWVulaebAv0R1GbexaNlhAGqE3DUg48EZWxeI6oLfrXURN9uFfgQs7FqDQfEBWIMr3jKEvGUIxCHRZ1j2weKQX3U%2BI03CXo1MoHLptKVEjqNQyeyYe07oy9Oxbq2YGEh2kCXRjNzxr2lG5%2BksXYbJqGqVMNih4D9C6TM3cuGGpqypusLXNF3xfgyt7Pnv%2FPxLByLR8I%2FccEuymL1RTlJxJ%2FIU0%2B1ZiH%2F7R1yQfZZ77%2BVmnW6yqQiOcqtNw2xGBK58cpADcZDBjCQhjR%2FqcVYdG8WpgywLn3c6rNJ4Sdc7V77NGyrBKDkXkxZbCn9K%2FQF2DvVnH7ZPUMlF%2BSrNdNVVdPXbSFXMdEOTeMn0UESzlciI0Lev4YQkt%2Bk6pnGa690kpTRdaBSS5oKj6u1LXmO8XNNwOZXNgHAU4f6h1IBal6PUoZmPbuIDDCg1PrFSY3RapQa9VWrkv06pITjY%2F3ilVgPLH0q9V6kRPJ1SA0dh5Qil3lFWSVVtd5%2BmNjUEzXQUqTrqYNM62tgPVaPSg9sPLWg2tEGozhha0wJ1lm1CC5y6DjjHqkAbg5rXhcIYGdSQnKiXPVsPHep%2F%2FKCmxh8%2FtLnpmNapNoN2xrS6Nu91Pc0OaFjjdNqnGtCAmsv%2Bg6wSJqyFDL8cTcnIOv4RTooOOVbcBrDeaGih61fFUZJcf4ZlNVEteVXUE%2BkgFrKhSHJZKcWfztqtNtJJ%2BAVzakBQnxxf8HHkdYaxsmSiS3p%2Fv2Zsy8y80l41yFT1x1pl0XocTcb7jZY78sEQt%2ByCICn4j5CjC5sForFmugwkYFxNEPqn4Wyc%2F4smz%2BPFJqHxOPxxEhIRPDWJ3mmin6Vz6Iuv24EqOMpBLItLdwcgtxcOouQfXoAXgh7Owf5H%2B4eiwLWWQELWAFpsPj8KilQQHn0dFtkgxxqMRHoJy8kkHPAPwbXooyScsBqN6%2BFwK1TBzHAbiFS4YBD2aLgtLdWOb8RMNWFNSHVIe2TE84ccs0d8deGDiRFXUknHcTWm2rd1phqXdv4oY93SZEEKgHUyWRB2uWargWlb3diXcRWF%2BHLzrceaEOf9loSOZyElj%2FlIcAKNAL7ivngalRCDza5C%2BK4B0tApfJdm0q3Jv4js4Qmk2zNqN7jzVvfcRJSvXaOhg%2FV0RkOzJEHrRPXXjISrMiIyTtIwGk%2FCJJ8eZT2xJ2XSsgtzEpzCnOwLwDfIFvOUcqmCPOf85tkT1CgXMq1cb5o9KYUdL0yfgHtkfy5PpqZbIoXd8yhvJVqVKLUnWl4vREspL3hpZh4c2d%2BwaOnWfLJBCHsWRh%2BD0JsGobotAB7o0KcFDRYOnMtSGeBpcG9tjVK71ew%2FFfDI0yRA2wIeqmmEuxvdQo4vv1tggNWR9N3UQV%2FIBZMN89AmqqChGhFkLLh7WNgeOhcegNOsxs0ID2ogioGtWYxxjjxgqBuJ22JCnd0zuOF%2BJtTg7LtlAopIdBc8qA4uAxvt5wGeDw%2FID7rUCI1vynN%2FjvjgyWvMMBBpwc9isRmSO%2BPreuc8Y6jW%2Br6DjSccUF9o5gCVvTKsXVs1aIK%2BBqvwX7UmeUWyRbxes2nbWp2pXQcDHzqHvVuji2FdCVqoy87pNvUABjJzSHWf2lONt05Meq0ayiJAnWro6DOyf5Pqdb0j1YBQWiXerWo02O7m58VWMTuB6hm1hqzpTSZ6hawitWLTwS6Q1ZSjcsMsFsgPArncKRCVUHxZfVH3dJxdfzeOK5SKj%2FNYlkym42GVTRN%2BK9IVu7XOpurAvhs2Ham2rVM2PaPFDEbLEzxNmkv06748wdtrxMqazYGj1mx%2B%2BvOPr780kN3T12uK4e%2Foek370vZF3aMQ6e23t1ZrPmlPMFK76anxkMGUMrxkysQQv1kk2w4NMnoNiNAn%2FXYEw4CBQcrihgvHths6rSaSEr5mPifj258E6sNqOl6GJ64FlMpjnQ4rd8Q1PthqnPCDMltOd2z1t2zT19QX%2Bsa3zWgMlJqB%2BOtWbNllbCVGfxSDLCPhRJxAJXygFDNrC%2FxbUwtdIY9nDZA1uC4qeobVnAT79ckJm5N87jGxk830O6Hjx5jOx%2BnkP%2FY0GopHNspzbm1SjKUYowd0G41pCx0cE%2Bs3cAOvQgDIqPv%2BNkt35NZizcq6G5lT3YYNftNy7d0tRA%2BEfY%2F00OVVPT6WvMft%2B%2FCzKqrVC0kr%2FHx5q%2FAtCMqFXr2QUHpg0%2FWEIgrVrow2Ex%2FNBjk9Ex9PTowL%2BF4rPr5UJoqgdCFD4gPkDDLEZsXH2M80tPMTJHkZHXtE2yn%2Bt5TLknc4A%2Bom975ulPENzFyxxo04PwKkYE6gW1TfHgWarbRyW%2Bja%2BW8SxcsZ%2B3TDOFh9Gtw2ibT9pFFiLG%2Br42mixLaGAxNRYqzZAEnPwbfR8IxIALavUQVTNLCv1Y9dbUeP6ifFwOh%2F)


## イベント駆動型スケーリングとサーバレス 

### ベストプラクティス
- オートスケーリングでスケーラビリティを確保する
- まずはモニタリングすることから

#### 垂直スケーリング
- スケールアップ or スケールダウン
- インスタンスのスペックの変更
- AutoScalingは対象外

#### 水平スケーリング
- スケールアウト or スケールイン
- AutoScalingの対象
- インスタンス数の変更

### メトリクスの収集 (CloudWatch)
- インスタンスをモニタリングしてメトリクスに加工する
- メトリクスに基づき通知を送信し、Auto Scalingアクションをトリガーする

#### 機能
- メトリクスはハイパーバイザーレベル(Xen)でシームレスに収集
- アプリケーションやサーバが生成したデータをカスタムメトリクスとして収集する機能
    - 空きメモリ
    - webページの読み込み時間
    - リクエストのエラー発生率
    - 同時処理数, スレッド数

#### クラウドデザインパターン
- 統合パターンのモニタリング
- ZabbixなどにCloudWatchのメトリクスをまとめる

#### CloudWatch Logs
- アプリケーションログファイルを保存、モニタリングする
- メトリクスはCloudWatch Logs へ永続的に保存可能

### Auto Scaling
- 指定された条件に基づきインスタンスを起動または終了する
- ロードバランサを使用している場合は追加したインスタンスを自動的に登録する
- 複数のAZで起動可能

#### 仕組み
- 何を
- どこで
- いつ

### ELB, CloudWatch, Auto Scaling
- 3つのサービスを連動させて使う

#### 最小キャパシティーサイズ
- AZの倍数

#### 最大キャパシティーサイズ
- 費用と相談

#### Auto Scalingステップ
- 細かく設定できる
- ウォームアップ期間を考慮する

#### 検討事項
- Auto Scalingのスラッシングを避ける
    - インスタンス立ち上げと削除が頻繁に発生し、リソースが使われない状態をなるべく作らない
    - スケールインは慎重におこない、急なインスタンスの終了を避ける
    - スケールアウトは迅速に、スケールインはゆっくり行う

#### EC2 Auto Recovery
- 物理サーバ障害時にEC2インスタンスを自動的に復旧する
    - ID, メタデータ, IPアドレスを維持する
    - メモリは消える

#### データストアのスケーリング
- RDSのスケーリング
    - インスタンスタイプを変更してスケールアップ,ダウンする
    - ストレージをスケールアップ
    - 読み込みトラフィック負荷をリードレプリカで軽減
        - 最大5つのリードレプリカを作成できる
        - 各レプリカは独立したエンドポイントとなる
        - master, standby は同期レプリ
        - read replica は非同期レプリ
- RDS の前にキャッシュ (ElastiCashe : Memcashed, Redis) を配置
    - はじめからElastiCasheを使うようアプリを作る必要あり

#### RDS書き込みのスケーリング
- シャーディングを使用してデータを大きなチャンクに分ける(シャード)


### Lambdaとイベント駆動型スケーリング
- ステートレスコードをイベント,タイムインターバルを指定して実行できる
- インフラ管理が不要


## インフラストラクチャの自動化

### ベストプラクティス
- 環境を自動化する
- 使い捨て可能なリソースを使用する

### Infrastructure as Code
- ソフトウェア開発のテクニック、プラクティス、ツールをインフラに適用
- 再利用、メンテナンス、拡張、テストが可能なインフラストラクチャを作成する

### CloudFormation

#### コードとしてのインフラストラクチャ
- JSONとYAML形式のテンプレートを使用してAWSリソースの起動、設定、接続ができる
- YAML形式が人気
- テンプレートからスタックが生成される

#### CloudFormationテンプレート作成に使用できるツール
- Simple JSONテキストエディタ
- CloudFormation Designer
- CloudFormer を使うとスタックからテンプレートが生成できる

#### テンプレート化のグルーピング
- ネットワークリソース、セキュリティリソース、アプリケーションリソースをそれぞれ個別のテンプレートに分ける

#### 要素
- Description
    - テンプレートの説明
- Metadata
    - ツールが必要とする追加情報
- Resources
    - スタックに含まれるリソースとその設定内容
    - ここが最も重要
- Parameters
    - ランタイムでテンプレートに渡せる値
- Mapings
    - 条件付きパラメータの値を指定
    - キーとそれに関連付けられた値
- Conditions
    - リソース作成時の条件を設定できる
- Outputs
    - スタックのプロパティを参照したときに返される値

- ポイント
    - `Fn::` で関数が使用できる
    - リソース属性:DependsOnでリソース作成タイミングを制御できる
    - 記載方法はマニュアルを参照

### その他の Infrastructure as Code サービス    
- CloudFormationはテンプレート作成が大変
- AWSを理解していないとテンプレート作成は難しい

#### Elastic Beanstalk
- webアプリケーションの自動デプロイ, スケーリングサービス
- EC2などサーバ周りのリソースも自動で作成される
- AWSのことをあまり知らなくでも利用できる
- ブルー／グリーンデプロイに対応

#### OpsWorks
- Chef,Puppetが利用できる構成管理サービス
- CloudFormationより抽象度が高い
- AWSの細かいチューニングには対応していない

#### EC2 Systems Manager
- 自動設定と大規模システムの継続管理を可能にする
- ソフトウェアインベントリを自動収集
- OSのパッチを適用
- システムイメージを作成
- コマンドを実行

#### EC2 Run Command
- シェルスクリプトやコマンドを実行する

#### サードパーティの自動化ソリューション
- EC2でChefなどを実行する
