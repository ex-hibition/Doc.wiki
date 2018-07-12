# 20180712_Architecting on AWS(3日目)

## 研修概要
- 日時
    - 7/10,11,12 9:30-17:30
- 場所
    - アルコタワー19F
- ポイント
    - 自分のPCもってた方が便利

## インフラストラクチャを疎結合化する

### ベストプラクティス
- `コンポーネントを疎結合にする`
    - EC2はELBで疎結合化する
    - システムをより疎結合にすることで
        - システムがスケールしやすくなる
        - システムの耐障害性が高まる

- `サーバではなくサービスを設計する`
    - サービス思考アーキテクチャ
        - アプリケーションコンポーネントが通信プロトコルを介して他のコンポーネントにサービスを提供するアーキテクチャ
        - サービスは一通り揃った機能の集まり

### マイクロサービスアーキテクチャ
- テキスト参照

### SQS(Simple Queue Service)
- `簡単かつ確実にコンポーネント間通信を行う`
- 完全マネージド型のメッセージキューイングサービス
- [AWS Black Belt Tech シリーズ 2016 - Amazon SQS / Amazon SNS](https://www.slideshare.net/AmazonWebServicesJapan/aws-black-belt-tech-amazon-sqs-amazon-sns)

#### 特徴
- どのような量のメッセージでも任意のレベルのスループットで転送でき、失われることもない
- メッセージ自体は256KBまで格納でき、これ以上のサイズはS3に格納してURLをメッセージに格納する
- 各メッセージは少なくとも1回は確実に配信される
    - 2回処理される可能性があるので、プログラム側で制御する必要あり
- 先入れ先出しは保障されない
    - 一部リージョンではFIFOキューが使える
- 保存期間を過ぎたものは削除
- `Queing Chain パターン` により非同期処理が可能

#### メリット
- スケーラブル
- 極めて信頼性が高い
- 使いやすい
- 読み取り／書き込みの同時実行が可能

#### メッセージの可視性
- 処理中のメッセージは可視性を変えて一時的に見えなくする
    - 処理中のメッセージはインフライトメッセージと呼ぶ
- メッセージの処理が正常終了した場合、キューからメッセージを削除する

#### 可視性のタイムアウト
- メッセージが正常に処理されなかった場合の考慮
- 一定時間が経過すると可視性が元に戻り見えるようになる

#### デッドレター
- 形式が不正などで正常に処理できないメッセージのこと
- なんども処理されるが、いつまでも処理完了できない

#### デッドレターキュー
- デッドレターを格納するキュー
- 規定回数、処理に失敗したメッセージ(デッドレター)が格納される
- デッドレターは管理者などか別途確認する運用などを検討する

#### キューの共有
- 他のAWSアカウントと共有可能

#### ユースケース
- ワークキュー
- バッチオペレーションのバッファリング
- リクエストのオフロード
- ファンアウト
    - SNSトピックとSQSを紐つけるパターン
- Auto Scaling

### SNS (Simple Notification Service)
- 他のサービスやアプリケーションに対応する通知のセットアップ、運用、送信が可能
- イメージ : メーリングリスト = SNSトピック
- パブリッシャー : メッセージを送る側
- サブスクライバー : メッセージを購読する側
    - メール
    - HTTP/HTTPS (LINE, Slackなどもこれで)
    - SMS
    - SQSキュー
    - モバイルプッシュメセージ
    - Lambda関数

#### 特徴
- サブスクライバーを柔軟につける／外すことができる
- 単一発行
- 順番は保証されない
- 取り消し不可
- HTTP/HTTPSの再試行 (よくある質問を参照)
- メッセージあたりの最大サイズは256KB (SQSと同じ)

#### SNS,SQSの違い
- メッセージの永続性
- 配信メカニズム
- プロデューサー／コンシューマー

### API Gateway
- アプリケーションの正面玄関としてデータ、ビジネスロジック、機能にアクセスするためのAPIを作成する  
- 数十万単位のリクエストを処理できる
    - 通常EC2インスタンスは数千が限界
- キャッシュ機能
    - スロットリング設定可能
- 認証機能
    - APIキーの作成、発行、認証チェック処理を実行
- 攻撃に対する保護機能
- サービスプロキシ
    - 細かいビジネスロジックがなければ直接DynamoDBなどに接続可能

#### サーバーレスアーキテクチャ
- 資料参照

### ウェブスケールストレージの設計
- `S3へ静的コンテンツを保存する`
    - 1バケットに101個以上のCRUDが発生する場合は以下が有効
    - ファイルのプレフィックスをランダムにすることでパーティションを分けられる

- `キャッシュ(CloudFront)を使用する`
    - コアインフラストラクチャへの負荷が減る
    - CloudFrontディストリビューション

- `DynamoDBなどNoSQLデータベースに非リレーショナルデータを保存する`
    - ユースケース
        - カートなどの一時データ
        - セッションデータ

- `リレーショナルデータをRDSに保存する`

#### DynamoDBのデータモデル
- スキーマレス
- テーブルには `パーティションキー設定が必須` で、これはプライマリーキーとなる
- テーブルには `ソートキーを任意で設定` 可能、パーティションキーとソートキーで抽出できる
    - パーティションキーだけでも指定できる
    - この場合、ソートキーの昇順／降順でソートできる
    - パーティションキー、ソートキー両方指定もできる

- テーブルに対してソートキーを複数設定したい場合はセカンダリインデックスを利用
    - `ローカルセカンダリインデックス`
        - ベーステーブルのパーティションキー ＋ 任意のソートキーを設定
        - ベーステーブルに設定したソートキーとローカルセカンダリインデックスのソートキーは同時に指定できない
    - `グローバルセカンダリインデックス`
        - ベーステーブルのパーティションキーと異なるパーティションキーを設定できる
        - この場合、ベーステーブルの情報をセカンダリインデックスのパーティションキーで絞っても一意となる保証はない

#### ベストプラクティス
- 項目は小さく保つ
- メタデータはDynamoDB、大規模なバイナリデータはS3へ
- 時系列データを保管する場合は、テーブルを1日、1週間、1ヶ月などの単位で作成する
- 条件付き、またはオプティミスティック同時実行制御による更新を使用する
    - 同時更新実行時にデータ取得時間を取得し変わってたら更新しない
- ホットキー、ホットパーティションが発生しないようにする

#### Amazon Aurora
- 安くて早いRDBMS
- MySQLと完全互換
- PostgreSQLと互換
- クラッシュからのすばやい回復
- リードレプリカを最大15個作成できる


## AWS Well-Architected Framework

### ベストプラクティス
- [ベストプラクティスPDF](https://d1.awsstatic.com/events/jp/2017/summit/slide/D2T1-1.pdf)
    - 質問事項のexcelリンクがついてる

#### 概要
1. 5つの柱(観点)
    - セキュリティ
    - 信頼性
    - パフォーマンス効率
    - コスト最適化
    - 運用性
        - 自動化／テスト
        - 今回は扱わない
1. 一般的な設計原則＋柱ごとの設計原則
1. 質問事項

#### 目標
- ユーザがアーキテクチャを評価し改善できるようにする
- 設計の決定がビジネスに与える影響をユーザが適切に理解できるようにする

#### 目的
- `アーキテクチャのベストプラクティス` に対する認識向上
- 無視されがちな `基礎的分野` への対応
- アーキテクチャを評価する一貫したアプローチを提供

#### 提供されないもの/されるもの
- 提供されない
    - 実装詳細
    - アーキテクチャのパターン
    - 関連する導入事例
- 提供するもの
    - xxx

### セキュリティ
- リスク評価と軽減戦略によってビジネスの価値を生み出しながら、情報、システム、アセットを保護する能力

#### ベストプラクティス
- `インフラストラクチャのすべてのレイヤーにセキュリティを構築する`

#### 設計原則
- すべてのレイヤーにセキュリティを適用する
- 追跡可能性を有効にする
- 最小限の原則を実行する
- 自分のシステムの保護に重点を置く
- セキュリティのベストプラクティスを自動化する

#### 主要サービス
- IAM
    - 権限管理
- KMS
    - 暗号化
- Amazon Inspector
    - EC2にInspectorエージェントを導入して利用する
    - 自動セキュリティ評価サービス 
    - 評価実行後、優先順位付き改善ステップを載せた詳細なレポートを作成

#### CloudFrontの独自SSLサポート
- デフォルトではディストリビューションドメイン名でHTTPSを介する
- SNI(Server Name Indication)独自SSL
    - 別途用意したSSL証明書が使える
    - 追加料金なし
- 専用IP独自SSL
    - 古いブラウザ対応
    - 別途費用がかかる

#### コンテンツをプライベート化する方法
- S3バケットでオブジェクトへのアクセスを制限する
- ユーザに署名付きURLの使用を要求する
- オリジンアクセスアイデンティティによるアクセス制限
    - クラウドフロントユーザであるOAIを作成
    - ユーザに変わってOAIがS3からオブジェクトを取得
    - ユーザからS3オブジェクトへの直接アクセスを防ぐ

#### KMS(Key Management Service)のエンベロープ暗号化
- AWSにおけるサーバサイドの暗号化すべてで利用される
- `CMK : カスタマーマスターキー`
    - KMS内に安全に保管される
- `DATA : 元データ(平文) `
- `DK : データキー`
    - データを暗号化するたびに生成される
- `_DATA_ : 暗号文 `
    - データはストレージに保存
- `_DK_ : 暗号化されたデータキー`
    - CMKで暗号化
    - 暗号化されたDATAと一緒にストレージへ保存
    - 暗号化前のDKは削除
- 利点
    - データキーが漏洩してもリスクが限定的
    - 大容量データ暗号化のパフォーマンスが向上

- [KMSによる暗号化/複合化の流れ](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=%E5%90%8D%E7%A7%B0%E6%9C%AA%E8%A8%AD%E5%AE%9A.xml#R7Vxbb6s4EP41lnYfWgHm%2Bhhy2ZV6KlXqSrvnkSQ04ZTEEXFO2%2FPr1wabi21S2pACyclDC2YwZr6ZzzP2JACON69%2FJcFufY%2BWYQwMbfkK4AQYhu5Al%2FyjLW9Zi6XDrGGVREsmVDQ8Rr9C1qix1kO0DPcVQYxQjKNdtXGBtttwgSttQZKgl6rYE4qrT90Fq1BqeFwEsdz6b7TE66zVNZyi%2Fe8wWq35k3Xby67Mg8XzKkGHLXseMOBT%2BskubwLeF3vR%2FTpYopdSE5wCOE4QwtnR5nUcxlS3XG3ZfbOaq%2Fm4k3CLm9xgsnH%2FDOJDyIecDgy%2FcWWkrxPSG3QA%2FSBZMLwIWNBfBvt1fm2PE%2FQcjlGMkvRWqKUfcuUpimPevkVbcru%2FSoJlRIYpNNMOHwKMw2Sb9mpoRc8cC6Imn407THD4Wvvyeq5SYqoh2oQ4eSMi%2FAZ2BzNSnffwUkBumgyodQlu6LHGgJnZKu%2B6UDU5YNpWa97SrljzFtQE1WtfqHpD0vzd%2FaOkfHTAcbQlOuUUU1E6PaEqiAhpfAvmYfyA9hGOEFXdHGGMNiWBURyt6AWMdhRHdrYgygqJ%2Fv013sQcx3Wwo8%2FfvK4os94GL3t4%2B7zZC0ASgB3LG9PXq0OzBZRceGtVYYIyTI7Nhco4efB0mGC%2FHYRMcRpMnYT%2BP5OjuIKfeDIAhqbwk9yhTgFANyWFh0syT7JTlOA1WqFtEE%2BLVr%2BARKua9o8Q4zeGT3DAiDQVPXxD1DVSueyZ9EHHdUbGhQ7JgkmxoeIgWYXcBtWaTcI4wNHPau8n0YmCyacG8HQwIqOyYzIcf56QoxXOX6%2BkUmIcuKqpJNxHv4J5KkCVuEPRFqcDtHxgTVQUIjLNJlouUzhiyk1%2BHpWUHIDFJUfMlEVXbCRF0FKBwjxqv9qtadtOxYZvWO%2BNcWCdP1AtlETQ09OeQC0ClY%2BhEXamBN34%2Fq4BRFU6YfygYJLmQL2sIxw%2B7oLUoF8I%2BUu%2B1EbEY1f5JI9CyvOugk5aYRM4HDaxZDapsfOPWfEoSYK3kgDzbNnI8wi1OgEbtiaoPOvxs%2BavK8J%2FRl0yWgMnKnjUM260W%2BjwqIVr%2B0SmYl3zuIXzn9hDK0Sm24P2LqcP3sWTi1mdvHtU%2FnRvdGu9UZfQHbg32u%2BEDUS3Qnbeo6jBknCaXHDQ4AlWb39hzGANh9VsmdWsLljNqYZ40G2ZpJxaktIksAZOUjX4lUIG2zWrkzvsEU3ZMk2N%2Fhn9AaYW8D3gQzC1gWcD1%2FnzU2nqQOlMWHo0FSmQey46k1ewTqAz8r7J23%2B0%2FVaz%2Bfn39Nzipw9hEpFhUrWnt5%2BXAh2ZAnVNDUb7qzBGLS%2FJWh84Lxnv8ZLuanaPiEieMhgREf4ZAc%2BhjOTOgJ8djAkpXRUj6aZISfJGlHcmSnJbZaTXCGeE5Fjs9LtMVo5VJqvzB2YKVjo13WxM%2BHLe1tv41euSvPVa8pYzgIGT93EuoEGlZnkVPrgxesTl8orh5O4dJr9U3s7LVY5kxmcLJRuUD%2FRnB3t%2BWDxTUhE3saeaZZh08%2FR8m9hQyIdNxR62rQDJ1vm%2B9knEptjEnprAnwB%2FBqYQuDogGeTUAT5xFyNtMagDZZdGkB14M37JSx3LA%2B4ITD3geekeo4A7h4DgFhMbqHGHEma7UpbAbiolDoROM8MwKvPLSajcGFVUcj8poZLvYZdhcVvwHcWu3xECu2D%2BEooLtGae0QZ9KZZQf9fgKCulOi7CUSwiSShdfBWO1WkZDk9gvjaJKHK5cipXMI%2BUXlSqcRTlODxybKD2My%2BQW8Lc0%2FKmunF0G%2B%2FC64HqUuuB1AMp0puLLgiyOywI4vNYLxZHyuylWgqBZvvs1VRRZj2hyJPxsOkD1qw4FasjpqFV%2BcPsEX1AGY9%2BmDT34XOb9KcmZPt4XY0sf7xu5%2BQJHKqS9ryg97L8zXhnuu51HQ6UE%2FlLLsSxOqzEgX2qxCkzG1SkGtBprNrzMpt15mIcqMjOL3TfBA68GAfWboJfdTWO%2BE3AryzHga1ufn98YSWr2uErK%2Fk6i1iz04AETdUXFlSbjyeSYGPNXs%2F3CjIjGlAxDreL39U4NUsiHVbjmK3Wi3RUjvNe3tklMZm9TdBVDN6XBN3ThDDWaTeMNesT7kurKTePJ9y9L%2F8xVSn3ldb%2FOB3W%2F5jyBrqk6P7snndY%2F%2BN2Wv9jqr4t49J1RDd1ERJIuO4VlJpYHdaaWIaEQVprQl5tRP9mlVWjSXoAgT9mB96UHbgTJuO7rGWkc2HIZVwuY0n9QH7Jk%2BPodHdRGIlfyLODmTgkcZAqYSZTfTVpABPh%2BTC1zGoH%2FqxRTySLaNTXFSUTwuqG4meOdFUu4Xzc7Mlp8bNh2cRe%2FDYbnP4P)

#### CloudHSM
- 専用ハードウェアセキュリティモジュールを使用して暗号キーを保護
- 厳しい暗号化キー管理要件への準拠に役立つ

#### S3データの保護
- デフォルトはプライベート
- アクセスコントロールリストで制御できる
- S3など一部のリソースは、リソース側にポリシーを設定できる
    - IAMの範囲内でアクセス制御ができる
    - Lambdaもポリシーを設定できる

#### AWS Directory Serviceによる認証
- フェデレーション機能
    - 外部サービスと連携する
    - Active Directoryなど

- STS(Security Token Service)
    - フェデレーティッドユーザ


### 信頼性

#### 設計原則
- 復旧手順をテストする
- 障害から自動的に復旧する
- 水平方向にスケールしてシステムの可用性を高める
- キャパシティーの推測を止める
- 変更管理を自動化する

#### 災害対策の一般的なプラクティス (RPO/RTOの高い順)
- `バックアップと復元`
    - S3にバックアップを保存する
    - AWS Import/Exportを使うと大容量データも移動が容易
    - 開始が簡単でコスト効率が高い

- `パイロットライト`
    - 通常運用時はDBのみレプリケーションしておく
    - ウェブサーバ、アプリサーバは停止状態
    - Route 53で切り替える
    - コスト効果が高い、常時稼働リソースが少ない(DBのみ)

- `完全に機能する低キャパシティーのスタンバイ`
    - ウェブサーバ、アプリサーバ含め起動状態
    - 本番トラフィックをいつでも、ある程度まで処理できる

- `マルチサイトアクティブ - アクティブ`
    - いつでもすべての本番負荷を処理できる
    - コストがかかる

#### ベストプラクティス
- 最初はシンプルに開始、徐々にレベルアップする
- ソフトウェアライセンスの問題を確認しておく
- DRの練習をする

#### AWSの災害対策の利点
- さまざまなサービスを利用できる
- コスト対RTO/RPOのトレードオフをコントロールできる

#### Amazon WorkSpaces
- デスクトップコンピューティングサービス

### パフォーマンスと効率
- 選択、確認、モニタリング、トレードオフ

#### 設計原則
- 先端技術の一般化
    - 機械学習など
- グローバル化を即座に達成
- サーバーレスアーキテクチャを使用
    - Lambdaなど
- より頻繁に実験
- システムへの深い理解

#### 手順
- 適切なEC2インスタンスサイズ/タイプを選択する
- できるかぎり水平スケーリングできるようにアーキテクチャを設計する

#### ストレージの比較
- インスタンスストア
    - EBSよりも高性能だがインスタンスを再起動するとクリアされる
    - 一部のインスタンスタイプでしか利用できない
    - 昔はEBSがなかったのでこれだった

#### データベースの比較
- DynamoDB, RDS, Redshift

#### Amazon ElastiCashe
- インメモリキャッシュを利用できるサービス
- Memcashed, Redisをサポートしている

#### Amazon Kinesis
- ストリーミングデータを効率良く処理できるサービス
- SQSに似ている
- SQSのメッセージ相当のレコードを処理する
- レコードは明示的に削除できないので、紐つく処理はそれぞれ異なる処理を実施する


### コストの最適化
- 柔軟なプラットフォームを活用してコスト効率を高める
- トラステッドアドバイザーを活用する

#### 設計原則
- 消費モデルを導入する

#### AWS無料利用枠
- 活用する

#### EC2購入オプション
- EC2オンデマンドインスタンス
    - 通常の利用形態
- EC2スポットインスタンス
    - ハードウェアの利用状況でスポット料金変化する (最大90%割引)
    - スポット料金が入札価格以下であればスポットインスタンスを利用できる
    - 支払いはスポット料金となる
    - スポット料金が入札価格を超えるとインスタンスがAWSによって削除される
    - 特殊なインスタンスタイプほど変動が大きい
    - SQSのワーカープロセス実行などで利用するケース
- EC2リザーブドインスタンス
    - 最大75%割引

#### Trusted Adviser
- ベストプラクティスを提供

#### AWS簡易見積もりツール
- 使用率に基づいてコストを見積もる
- 無料利用枠を考慮しない価格で見積もれる

#### AWS総所有コスト(TCO)計算ツール
- オンプレなど現状のコストが見積もれる
- 簡易見積ツールと組み合わせて使うとよい


## その他
- hirm@amazon.co.jp でフォローアップあり　

