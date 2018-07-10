# 20180710_Architechting on AWS(1日目)

## 研修概要
- 日時
    - 7/10,11,12 9:30-17:30
- 場所
    - アルコタワー19F
- ポイント
    - 自分のPCもってた方が便利

## インフラストラクチャ
- リージョン > AZ (アベイラビリティゾーン) > DC (データセンター)
    - リージョンは複数のAZから構成される
    - AZは複数のDCから構成される

### データセンター
- データセンター内の物理サーバ = ホストコンピュータ
- すべてオンライン

### リージョン
- リージョン間のデータレプリケーションはユーザが実施
    - ネットワークはパブリックを利用
    - バックボーン回線も利用可能

### エッジロケーション
- 利用者は意識しない
- DNS (Route53) の名前解決で利用
- CDN (Contents Derivery Network : CloudFront) で利用
    - 世界中でコンテンツをキャッシュしている

## マネージドサービス

### AWSの責任共有モデル
- インフラ、基盤サービスはAWSが責任を持つ
    - クラウド自体のセキュリティ
- データはユーザが責任を持つ
    - クラウド内のセキュリティ

### クラウド導入フレームワーク
- 導入
    - CAF (Cloud Adaption Framework)
- 設計
    - Well Architected Framework (W-A)

### S3
- オブジェクトストレージ
    - Cybderduck を使うとS3がエクスプローラ的に使える
    - 非エンジニアに使ってもらうのに良さそう

### EBS (Elastic Block Store)
- ブロックストレージ
    - EC2と一緒に利用するディスク
- SSD,HDDを選べる
    - SSDはIOPSが有利
        - 小さなファイルの一時的な読み書き
    - HDDはスループットが有利
        - 巨大なファイルの連続的な読み書き
    - SSDはプロビジョンドIOPSが選べる 
        - 必要なIOPSを事前に選ぶと割安になる

### Glacier (グレイシャー)
- 氷河を意味するデータアーカイブサービス
- ボールトロック機能で削除不可を設定できる
- S3のライフサイクルポリシーを利用して保存期間に基づいて保存先変更,削除ができる

### RDS (Relational Database Service)
- リレーショナルデータベースをマネージドサービスとして利用できる
- 指定した時点の状態に簡単に戻せる

### DynamoDB
- 超高速NoSQLデータベース
- テーブルサイズに制限なし
- 内部的にはSSDを利用
- スループットキャパシティー要件を指定できる
    - RCU (Read Capacity Unit)
    - WCU (Write Capacity Unit)

## アカウント

### IAM
- AWSリソースに対するユーザーの認証と認可を集中管理
- ユーザ、グループ、ロールを作成しポリシーを適用してAWSリソースへのアクセスを制御
- コンテキストに基づいて必要な認証情報を管理
    - 特定時間帯のみアクセス可能にするなど

### IAMポリシー
- AWS各種サービス(IAMエンティティ)の権限を制御できる
    - ベストプラクティスは最小権限の原則に従う
- ポリシーの考え方
    - 許可ポリシー, 拒否ポリシーは常に拒否ポリシーが優先される
    - ポリシーなしは拒否と同等
- IAMエンティティ
    - IAMユーザ、IAMロール、プログラムなどIAMポリシーを適用できるもの

### ルートアカウント
- 管理者ユーザ
    - 複数ユーザで共用するしかない
    - 通常運用では利用しない
- メールアドレス＆パスワード
    - マネジメントコンソールログイン用
- アクセスキーID／シークレットアスセスキー
    - プログラム認証用 (SDK,CLIなど)

### IAMユーザ
- IAMポリシーが設定できる
    - AWS各種サービスの権限を制御できる
- ユーザID＆パスワード
    - マネジメントコンソールログイン用
- アクセスキーID／シークレットアスセスキー
    - プログラム認証用 (SDK,CLIなど)

### IAMグループ
- IAMポリシーが設定できる
    - AWS各種サービスの権限を制御できる
- IAMユーザをまとめたIAMグループを作成できる
    - グループに対してポリシーを設定できる
    - IAMグループにIAMユーザを所属させる

### IAMロール
- IAMポリシーが設定できる
    - 事前にロールとして権限をまとめて設定できる
    - AWS各種サービスの権限を制御できる
    - 一時的な設定も可能
    - IAMユーザだけでなく、プログラム(EC2,Lambdaなど)にロール経由で権限を付与できる
- 他のAWSアカウントにもロールを与えることができる
    - クロスアカウントアクセス

### 企業でAWS利用1日目に行う作業
1. ルートアカウントの使用を停止する
1. 多要素認証を設定する
1. CloudTrailを有効化
    - APIコールを監視
1. Configを有効化
    - リソース変化を監視
1. 請求レポートを有効化する
    - 1日1回請求状況レポートが届く

## 環境設計

### リージョンの選択
- データ所有権とコンプライアンス要件を確認する
- ユーザやデータセンターにどの程度近いか
- サービスや機能がすべて揃っているか
- もっとも費用効果の高いリージョンかどうか

### アベイラビリティーゾーンをいくつ使うか
- ベストプラクティス
    - 1リージョンにつき2つのアベイラビリティーゾーンを設定する
- ELB, IGWなどはAZの外に位置するが可用性は担保される
- AZを2つ以上使うケース
    - スポットインスタンスを使う場合
    - RDSを利用する場合

### すべてを1つのVPCに収められるか
- 限定的な状況では1つのVPCでも問題ない
    - 小規模サービス
- 通常はマルチVPCを検討する

#### AWSインフラストラクチャパターン
- マルチVPCパターン
    - 共有サービス, 開発, テスト, 本番 をVPCで分ける
    - VPCピア接続で共有サービスを共有可能
- マルチアカウントパターン
    - Organization(組織)機能を使うとアカウントを複数作れる
    - 不要になった場合にアカウントごと削除できる
    - VPCで分けれないリソースを分割できる
        - VPCの外、AZの中で提供されるサービス (DynamoDB, S3)
        - DyanmoDB, S3はパブリックインターネットを経由せずに接続するためVPCエンドポイントが提供される

### VPCのサブネット分割をどうするか
- ベストプラクティス
    - プライベート, パブリック の2つ用意する

[VPCとサブネット](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Architecting_on_AWS_1day.xml#R7Vtbc%2BMmFP41nmkf4hFC10fLcbad2XYyk05325cMkYitriw8Mo6d%2FvqCBJYEKHZiKetN7Xg34oAQfN%2B5wBEZwely96lAq8VvJMHZyLaS3Qhej2zbBgCwX1zyXEkcXwjmRZpUoobgLv0XC6ElpJs0wetWQ0pIRtNVWxiTPMcxbclQUZBtu9kjydpPXaE51gR3Mcp06Zc0oQshBZZVV%2FyC0%2FlCPDpwRcUDir%2FNC7LJxfNGNnwsP1X1Esm%2BRPv1AiVk2xDB2QhOC0JodbXcTXHGsZWwVffddNTux13gnB5zg5cA3%2FXDxAr90AF2cOVUPTyhbIPlFMqB0mcJTjk9zDsAIxihIhb8OayUoPWirLJYYU0L8g1PSUaK8k5olR9W85hmmZTnJGd3R%2FMCJSkbtSKu%2BpAk2FwiIeMdxWSZxuL6keT0Bi3TjCvdn7hIUI6EWIwQ2KJsGtOCLjMxJx1FAewTLijeNUQC1U%2BYLDEtnlkTaQNQMCwsAHiivK31yfOFbNFQJShVAwkdnu%2F7rnlkF4LKI2kN304rsJq8gp545R3eIkpxkTNhwIYC2T9Q%2Fv6BWXcV1kOdddvEuu31wDq8kPweJHuWd5hkbyiSj3DQZEOzNGfcyeDYIpcX%2BGRTFu4%2Bowec3ZJ1SlPCKXoglJJlo8EkS%2Be8gpIV1xdRihl4uGgDy7hb8ecvd3O%2BJhij7RqOn9KCblB2vyrSJ0TxfZyRTaKoECPqxg1c6HTr0RCWCQ3%2B2MCZ45xOmatRNvn7Cmm0sZlQBdOWDQowDOan8aLSt0yThD8m2i5Siu9WKObP3DKimKz2CVZPWPuHvaBjso8%2BIp8J6%2FjjYu2Bw85oKKz9QePNjRteu96J8cYxxpk%2BdNxr67ht8CdG4ANwOvDBBfg98BCC44APw9OBH3YZfd7Ae7Z3GHh7IOBlYuCCfJevMSHfh6%2BRqZwm8jM4CuAoBPLCExeTibhgX35hjyY34iJy1cbBdbsx%2BwYfN06ra6K9i2pwuF%2BT9h2ogWFneOHw9XYIve%2FIoWHjJ9jwJXWhZMyRVaG4iKY1PxcyTQYJTWS6Q5GpbwkvZPa5NnlXMvU956%2BfvrxueXIQd7ZIuY74z6BZEgjdFo7AgRqOfqjDCPtYaOjbyT9v2V0MXVhiJO0hkGaw12xpGOG1ajNRU%2Fvrnn5EboLAUaKPr3ET2jo3ksKTuNF3nBduXuAGevreaDBu9E3p75M%2FmOCD%2BCDbc8buu3kh27DRHG6pPPNHoVNbzSTqiPDs66lV9TCihvkAa2xb1pj9sJnyyGRdsdo5LbmxMsJCdKN12bBsaikt0%2Fn2ald%2BGs1%2F4nGNjZnNLpiKwUegw64ZCDfadIwgsP9BOXfWLet8Im4PpvIi%2BvnNDuLlff%2FjYw%2FvtAbb918pqS7jiybTfmN%2FTuEkS%2Bje%2BA%2B5Rj1fk2Be9UqziNXmIUtjqcOzvec1Wwlr4r%2BPufxfbQR69nvayBGv3HGeTPiRJL5bytB6zV9qN7dcbO7F81exFyoLf%2FECi3msuEvpV9mOXdc1ndCtyaaIcTuYUVTMsWgmFo04aZ2A0vFt4GfaOElZgTNE0yfcGoMJUvGEW5KyAXfS57oKK9V0xF01MXpHQOlIpbfCQOuoZHg%2F7eNIP%2BIV%2FPGkVzzvae8k3T6JdYnOmdAOAiUb%2BlbatbSqmvLuoJ2Rg54bzVa8wbp7wHtQxXMC68VheeFLzdlF9fw3a6AhfXRObkce2WwoYHDRv1Pdjp5m6s3tgE7S%2FZNYD8%2BadRi4%2FbAOA%2FtdvI6rnuY94HaU9qf7HT1FVy%2Bux2J1rajkh8kxayd6ZUxt5pgtg%2Fb2kWOGBltnRnUniqSgCzInOcpmtVSBoOkGhKlbY%2BC4LXMPXFm%2BxUXKhsmBr0PE3j8o8YIX1Rv%2BwZQ%2Bi20G2lDCRPUwPxN%2BoPDlE5kt5xLozgUeu6Z5ndt4rZG6DlCcgder0UE4DPU11UdTb1oqfB%2FqwSDU69yGynsloDj6jojxah0KzZGpN8et5%2B9nn%2FVM2vkcHBarl%2FuMoOT%2BAWUoj8v7TAeHvUHT0S5smzcjx5CO9gzpaN%2FuVrej%2Fb6ejt7ihzMmDsd2B03Dnu%2BGbtC2IMMbGMfVSXJ6OJwmNeRC0qHX9KESKg1%2FFDUYSfr2ibvAKmUa2qOZM4quZQ4W1InWyOJcipytngGfNHp4c3K8SueWAwhZlcflLCK0MsZAZoN5glfTLUkz042M6VnHmrihF6tGyBY3NaJ4tBLKZ5eBHgY9%2BVL1sLppCW06yPiWZC0r1n9HWcXM%2Bo9V4ew%2F)

#### サブネットとは
- サブネットはVPCのCIDRを分割したネットワークセグメント/パーティションである
- サブネットはAZをまたげない
- 一般的なルーティングテーブル = ルートテーブル

#### サブネットの割り当て
- パブリックサブネットよりもプライベートサブネットに実質的により多くのIPを割り当てる
    - オートスケール時に使う
    - パブリックに配置するものは通常あまりない
    - 1,2ビット(2,4倍)多く設定する
    - パブリック/24=256個のIP, プライベート/23=512個のIP
- 小さいサブネットより大きいサブネットを検討する

#### サブネットのタイプ
- データストア
    - プライベート
- バッチ処理
    - プライベート
- バックエンド
    - プライベート
- ウェブアプリケーション
    - パブリックまたはプライベート
    - ELBを利用するとプライベートに構築可能

#### セキュリティグループ
- VPCにおける仮想ファイアウォール
    - 必須設定
    - インスタンス単位で制御
    - ホワイトリストとして利用
    - ステートフル
        - リクエストの通過を許可したらそのレスポンスも通過させる
    - `特定セキュリティグループ経由の通信を許可` といった指定が可能
    - デフォルト
        - インバウンド拒否
        - アウトバウンド許可

#### ネットワークACL
- VPCにおけるセキュリティのオプションレイヤー
    - オプションで利用
    - サブネット単位で制御
    - ブラックリストとして利用
    - ステートレス
        - リクエスト／レスポンスを明示的に指定する
    - デフォルト
        - インバウンド許可
        - アウトバウンド許可

#### VPCへのトラフィックを制御する
- パブリックIPは無料で利用できる
- Elastic IP(固定IPアドレス提供サービス)は無料
    - 保持しているだけで利用していないと有料

#### VPCフローログ
- VPC内のトラフィックフローをキャプチャーできる

#### VPCピア接続
- 複数のVPCを相互に接続できる
    - プライベートIPアドレスを利用する
    - IP空間は重複できない
        - ex. 10.0.x.x と 10.0.x.x は接続できない
    - リージョンをまたいでVPCピア接続が可能
    - 推移的なピア関係はサポートされていない
    - 異なるAWSアカウント間でも確立される

### オンプレミスコンポーネントをAWS環境に統合する

#### VPN接続
- 仮想プライベートゲートウェイ(Virtual Private Gateway : VGW)をVPCに設定する
- 2つのエンドポイントを利用して可用性を確保する
- 1つのVGWに対して最大10個のVPNを張れる

#### Direct Connect
- AWS Direct ConnectロケーションとユーザのWANを専用線で接続する
- AWS側はVGWを利用する
