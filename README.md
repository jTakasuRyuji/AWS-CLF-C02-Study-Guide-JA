# AWS CLF-C02 学習ガイド

> [!TIP]
> **CBT 模擬試験シミュレーター（GitHub Pages）**: ブラウザからそのまま本試験モード・タイムアタックモード（5分/10分/15分）・学習モードを体験できます。  
> 👉 **[AWS CLF-C02 模擬試験 (CBT) を今すぐ受験する](https://jtakasuryuji.github.io/AWS-CLF-C02-Study-Guide-JA/)**

このスタディガイドは、**AWS 認定クラウドプラクティショナー（CLF-C02）** 試験に合格するために役立つ日本語学習ガイドです。CLF-C02 の最新公式試験ガイド（2026年10月29日改訂 v1.3 準拠）に沿って、4 つの試験分野・主要 AWS サービス・料金体系・サポートプランを体系的に整理し、サービス名称変更や非推奨・試験範囲変更もトラッキングしています。

このガイドを参照しながら、以下の公式リソースと組み合わせて学習するのが理想的です：

  1. <a href="https://skillbuilder.aws/">AWS Skill Builder</a>（AWS Cloud Practitioner Essentials 日本語コース / AWS Cloud Quest）
  2. <a href="https://aws.amazon.com/jp/certification/certified-cloud-practitioner/">AWS 公式認定ページおよび公式練習問題集</a>
  3. 下記の推奨リーディングリストに含まれるホワイトペーパー・FAQ

*備考*:
CLF-C02 はロール（職種）を問わず AWS クラウド全体の基礎知識を証明する Foundational（基礎）レベルの認定資格であり、コーディング能力は問われません。AWS を実際に触る前に、<a href="https://aws.amazon.com/free/">無料利用枠（AWS Free Tier）</a>の対象範囲を確認しておきましょう。

## 目次
1. <a href="#introduction">はじめに (Introduction)</a>

2. <a href="#domain-1-cloud-concepts">分野 1: クラウドのコンセプト (Cloud Concepts - 24%)</a>

3. <a href="#domain-2-security-and-compliance">分野 2: セキュリティとコンプライアンス (Security and Compliance - 30%)</a>

4. <a href="#domain-3-cloud-technology-and-services">分野 3: クラウドテクノロジーとサービス (Cloud Technology and Services - 34%)</a>

5. <a href="#domain-4-billing-pricing-and-support">分野 4: 請求、料金、およびサポート (Billing, Pricing, and Support - 12%)</a>

6. <a href="#service-name-changes-and-deprecation-tracking">Service Name Changes and Deprecation Tracking (サービス名変更・非推奨トラッキング)</a>

---

## Introduction

- **公式試験ガイド（日本語）**: <a href="https://docs.aws.amazon.com/ja_jp/aws-certification/latest/cloud-practitioner-02/cloud-practitioner-02.html">AWS Certified Cloud Practitioner (CLF-C02) 試験ガイド</a>（<a href="https://docs.aws.amazon.com/ja_jp/aws-certification/latest/cloud-practitioner-02/cloud-practitioner-02.pdf">PDF 版</a>）
- **公式試験ガイド（英語）**: <a href="https://docs.aws.amazon.com/aws-certification/latest/cloud-practitioner-02/cloud-practitioner-02.html">AWS Certified Cloud Practitioner (CLF-C02) Exam Guide</a>（<a href="https://docs.aws.amazon.com/aws-certification/latest/cloud-practitioner-02/clf-02-revisions.html">改訂履歴</a>）

### 試験概要 (CLF-C02):
| 項目 | 内容 |
| --- | --- |
| 試験レベル | Foundational（基礎） |
| 試験時間 | 90 分 |
| 問題数 | 65 問（採点対象 50 問 ＋ 採点対象外 15 問） |
| 出題形式 | 択一選択問題 / 複数選択問題 |
| 合格スコア | 700 / 1,000（100〜1,000 の換算スコア） |
| 受験料 | 100 USD |
| 推奨経験 | AWS クラウドに関する最大 6 か月程度の経験（非エンジニア・ビジネス職も含む） |

### Exam Content Breakdown:

| 分野 | 内容 | 配点比率 |
| --- | --- | --- |
| 分野 1 | クラウドのコンセプト | **24%** |
| 分野 2 | セキュリティとコンプライアンス | **30%** |
| 分野 3 | クラウドテクノロジーとサービス | **34%** |
| 分野 4 | 請求、料金、およびサポート | **12%** |

### Recommended Reading:
1. <a href="https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html">Overview of Amazon Web Services</a>
2. <a href="https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html">AWS Well-Architected Framework</a>
3. <a href="https://aws.amazon.com/jp/cloud-adoption-framework/">AWS Cloud Adoption Framework (AWS CAF)</a>
4. <a href="https://aws.amazon.com/jp/compliance/shared-responsibility-model/">AWS 責任共有モデル</a>
5. <a href="https://aws.amazon.com/jp/pricing/">AWS の料金の仕組み</a>
6. <a href="https://aws.amazon.com/jp/premiumsupport/plans/">AWS サポートプランの比較</a>

---

## Domain 1: Cloud Concepts

採点対象コンテンツの **24%** を占める分野です。AWS クラウドの価値、設計原則、移行戦略、クラウドエコノミクスを理解します。

### 1.1 AWS クラウドの 6 つの利点（Value Proposition）
1. **固定費を変動費に（Trade fixed expense for variable expense）**: サーバーやデータセンターへの多額の初期投資（設備投資 / CapEx）ではなく、利用した分だけ支払う変動費（運用費 / OpEx）へ切り替えられます。
2. **規模の経済によるメリット（Benefit from massive economies of scale）**: 世界中の数十万の顧客の利用を集約することで、AWS は継続的な値下げを実現しています。
3. **キャパシティの予測が不要（Stop guessing capacity）**: 需要を事前に予測して過剰投資したり不足させたりする必要がなく、必要に応じて数分でスケールアップ/ダウンできます。
4. **スピードと俊敏性の向上（Increase speed and agility）**: 新しい IT リソースを数週間ではなく数クリック・数分で調達でき、実験コストと市場投入までの時間を劇的に短縮できます。
5. **データセンターの運用・保守への投資が不要（Stop spending money running and maintaining data centers）**: ラックの設置や電力管理などの差別化につながらない重労働（undifferentiated heavy lifting）を AWS に任せ、自社のビジネス価値創出に集中できます。
6. **数分で世界中にデプロイ可能（Go global in minutes）**: AWS のグローバルインフラストラクチャを活用し、最小限のコストで世界中の顧客に低レイテンシーでアプリケーションを提供できます。

### 1.2 AWS Well-Architected Framework（6 つの柱）
クラウド上で安全・高パフォーマンス・レジリエント・効率的なインフラを設計・運用するためのフレームワークです：

| 柱（Pillar） | 主な内容・キーワード |
| --- | --- |
| **運用上の優秀性 (Operational Excellence)** | コードとしての運用（IaC）、小規模で可逆的な頻繁な変更、運用手順の定期的な改善、障害からの学習 |
| **セキュリティ (Security)** | 最小権限の原則、多層防御、トレーサビリティ、保存時・転送中のデータ保護、セキュリティイベントへの備え |
| **信頼性 (Reliability)** | 障害からの自動復旧、復旧手順のテスト、水平スケーリングによる高可用性、キャパシティの自動管理 |
| **パフォーマンス効率 (Performance Efficiency)** | 高度なテクノロジーの民主化、数分でのグローバル展開、サーバーレスアーキテクチャの活用、適切なリソース選択 |
| **コスト最適化 (Cost Optimization)** | クラウド財務管理の実装、従量課金モデルの活用、マネージドサービスの採用、支出の分析と帰属（タグ付け） |
| **持続可能性 (Sustainability)** | 環境負荷の理解、リソース利用率の最大化、マネージドサービスや効率的なハードウェア（Graviton 等）の採用による省電力化 |

### 1.3 AWS クラウド導入フレームワーク（AWS CAF）
組織がクラウド導入を成功させるためのガイダンスを提供するフレームワークで、**6 つのパースペクティブ（観点）** に分かれます：
- **ビジネス重視の 3 観点**:
  - **ビジネス（Business）**: IT 戦略とビジネス目標の整合、投資対効果（ROI）の最大化
  - **ピープル（People）**: 組織文化の変革、人材育成・トレーニング、スキルギャップの解消
  - **ガバナンス（Governance）**: クラウド財務管理、リスク管理、コンプライアンスとポートフォリオ管理
- **技術重視の 3 観点**:
  - **プラットフォーム（Platform）**: エンタープライズ規模のクラウドアーキテクチャ設計・モダナイゼーション
  - **セキュリティ（Security）**: 機密性・完全性・可用性の確保、ID・データ保護
  - **オペレーション（Operations）**: 日常運用、監視、インシデント対応、自動化

### 1.4 クラウド移行戦略（7R）
オンプレミスから AWS への移行アプローチは以下の 7 つ（7R）に分類されます：
1. **リホスト（Rehost / リフト＆シフト）**: アプリケーションを変更せずそのまま AWS へ移行（例：AWS Application Migration Service）。最も迅速。
2. **リプラットフォーム（Replatform / リフト＆リシェイプ）**: コアアーキテクチャは変えずに一部のクラウド最適化を実施（例：自己管理 DB を Amazon RDS へ移行）。
3. **リファクタリング / リアーキテクト（Refactor / Re-architect）**: サーバーレスやマイクロサービスなどクラウドネイティブ機能を活用して再設計。最も高コストだが長期的な効果が大。
4. **再購入（Repurchase / ドロップ＆ショップ）**: 既存システムを SaaS 製品（例：CRM を Salesforce へ、AWS Marketplace 製品等）へ置き換え。
5. **再配置（Relocate）**: ハイパーバイザーレベルで大規模な VM 群をそのまま移行（例：VMware Cloud on AWS）。
6. **リテイン（Retain / 保持）**: 移行せずオンプレミスに残す（規制要件や近期廃止予定のシステム等）。
7. **リタイア（Retire / 廃止）**: 不要になったアプリケーションを廃止・停止する。

### 1.5 クラウドデプロイメントモデルとエコノミクス
- **デプロイメントモデル**:
  - **クラウド（クラウドネイティブ / パブリッククラウド）**: すべてのインフラを AWS 上に構築・移行。
  - **ハイブリッド**: オンプレミスの既存資産と AWS を連携（AWS Direct Connect、VPN、Storage Gateway、Outposts 等）。
  - **オンプレミス（プライベートクラウド）**: 自社データセンター内にリソースを配置。
- **クラウドエコノミクス**:
  - **ライトサイジング（Right-sizing）**: ワークロードに対して過剰でも過小でもない最適なインスタンスタイプ・サイズを選択。
  - **自動化（Automation）**: CloudFormation、Auto Scaling 等により運用コストと人為的ミスを削減。
  - **マネージドサービス / サーバーレス**: RDS、Lambda、Fargate 等の利用により、インフラ管理コストを削減。

---

## Domain 2: Security and Compliance

採点対象コンテンツの **30%** を占める重要分野です。責任共有モデル、IAM、コンプライアンス、主要セキュリティサービスを理解します。

### 2.1 AWS 責任共有モデル（Shared Responsibility Model）
セキュリティとコンプライアンスは AWS と顧客の双方が責任を分担します：
- **AWS の責任（「クラウドのセキュリティ」 / Security OF the Cloud）**:
  - 物理データセンターのセキュリティ（入退室管理、環境管理、物理メディア破棄）
  - 物理ハードウェア（サーバー、ストレージ、ネットワーク機器）
  - 仮想化レイヤー（ハイパーバイザー）、グローバルインフラストラクチャ（リージョン、AZ、エッジロケーション）
- **顧客の責任（「クラウド内のセキュリティ」 / Security IN the Cloud）**:
  - 顧客データ（分類、暗号化、アクセス制御）
  - IAM（ユーザー、ロール、権限管理、MFA）
  - OS のパッチ適用・ファイアウォール設定（**EC2 のような IaaS の場合**）
  - ネットワークトラフィック保護（セキュリティグループ、NACL、TLS 暗号化）
- **サービス種別による境界の変化**:
  - **EC2（インフラサービス）**: ゲスト OS のパッチ適用やセキュリティ設定は**顧客の責任**。
  - **RDS / Lambda / S3（マネージド / 抽象化サービス）**: OS やプラットフォームのパッチ管理は **AWS の責任**、データとアクセス権限は**顧客の責任**。
- **共有制御（Inherited / Shared Controls）**: パッチ管理、構成管理、意識向上とトレーニングなど。

### 2.2 AWS Identity and Access Management (IAM) とアクセス管理
- **ルートユーザー（Root User）**: アカウント作成時の最高権限ユーザー。日常業務では使用せず、**必ず MFA を有効化**し、アクセスキーは作成しないのがベストプラクティス。
- **IAM ユーザー**: 特定の個人やアプリケーションに紐づく永続的な ID。
- **IAM グループ**: 複数ユーザーに共通のポリシーを一括付与するための集合（ネスト不可）。
- **IAM ロール**: EC2 や Lambda、クロスアカウントユーザー等が一時的な認証情報（AWS STS）を引き受けて利用する ID。アクセスキーのハードコードを避けるために推奨。
- **IAM ポリシー**: 許可（Allow）または拒否（Deny）を JSON で定義。**最小権限の原則（Principle of Least Privilege）** に従い、必要最小限の権限のみ付与します（明示的 Deny が最優先）。
- **AWS IAM Identity Center（旧名称: AWS Single Sign-On / AWS SSO）**: AWS Organizations 配下の複数アカウントおよびビジネスアプリへの SSO を一元管理。
- **AWS Organizations & SCP（サービスコントロールポリシー）**: 複数アカウントを組織単位（OU）で一元管理し、アカウント全体で利用可能なサービスの最大権限（ガードレール）を制限。
- **AWS Control Tower**: ベストプラクティスに沿ったマルチアカウント環境（ランディングゾーン）を自動構築・統制。
- **Amazon Cognito**: Web・モバイルアプリのエンドユーザー向け認証・認可（ユーザープール / ID プール）。
- **AWS Directory Service**: AWS 上で Microsoft Active Directory を利用・連携。
- **AWS Resource Access Manager (RAM)**: VPC サブネットや Transit Gateway 等のリソースを複数 AWS アカウント間で安全に共有。

### 2.3 主要セキュリティ・コンプライアンスサービス
| サービス | 役割・ユースケース |
| --- | --- |
| **AWS Artifact** | AWS のコンプライアンスレポート（SOC、ISO、PCI DSS 等）や契約書（BAA 等）をダウンロードするセルフサービスポータル |
| **AWS KMS (Key Management Service)** | 暗号化キーの作成・管理・ローテーションを行うフルマネージドサービス（S3・EBS・RDS 等と統合） |
| **AWS CloudHSM** | 顧客専有の物理ハードウェアセキュリティモジュール（FIPS 140-2 Level 3 準拠の厳格な要件向け） |
| **AWS Certificate Manager (ACM)** | ALB・CloudFront・API Gateway 向けの SSL/TLS 証明書の発行・自動更新（パブリック証明書は無料） |
| **AWS Secrets Manager** | DB パスワードや API キーを安全に保管し、**自動ローテーション**を実行 |
| **AWS Shield** | DDoS 攻撃からの保護（**Standard**: 全ユーザー無料 / **Advanced**: 有料、SRT サポート・コスト保護付き） |
| **AWS WAF (Web Application Firewall)** | レイヤー 7（HTTP/HTTPS）で SQL インジェクションや XSS などの Web 攻撃を防御 |
| **AWS Firewall Manager** | Organizations 全体の複数アカウントの WAF・Shield・セキュリティグループ等を一元管理 |
| **Amazon GuardDuty** | 機械学習を用いて CloudTrail・VPC フローログ・DNS ログから不正アクセスや暗号通貨マイニング等の**脅威を検出** |
| **Amazon Inspector** | EC2・ECR コンテナイメージ・Lambda 関数の**ソフトウェア脆弱性（CVE）** やネットワーク露出を自動スキャン |
| **Amazon Macie** | 機械学習で S3 バケット内の**機密データ（PII：個人識別情報等）** を自動検出・保護 |
| **AWS Security Hub** | GuardDuty・Inspector・Macie 等のセキュリティ検出結果を一元集約し、コンプライアンスチェックを実行 |
| **Amazon Detective** | セキュリティインシデントの根本原因をグラフ分析で迅速に調査 |
| **AWS Config** | AWS リソースの設定変更履歴を記録し、コンプライアンスルールへの準拠を継続的に評価 |
| **AWS CloudTrail** | アカウント内の**すべての API コール・操作履歴（誰が・いつ・何をしたか）** を監査ログとして記録 |

---

## Domain 3: Cloud Technology and Services

採点対象コンテンツの **34%** を占める最大の分野です。グローバルインフラストラクチャと各カテゴリの主要サービスの役割・使い分けを押さえます。

### 3.1 AWS グローバルインフラストラクチャ
- **AWS リージョン（Region）**: 世界各地の独立した地理的エリア（例：東京 `ap-northeast-1`）。選択基準は**コンプライアンス（データレジデンシー）、ユーザーへの近さ（レイテンシー）、利用可能なサービス、料金**の 4 つ。
- **アベイラビリティゾーン（AZ）**: リージョン内にある物理的に分離された 1 つ以上の独立したデータセンター群（独立した電源・冷却・ネットワーク）。高可用性のため複数 AZ への分散配置（Multi-AZ）が推奨されます。
- **エッジロケーション（Edge Locations）**: Amazon CloudFront や Route 53 がコンテンツをキャッシュし、ユーザーに低レイテンシーで配信するための拠点。
- **AWS Local Zones**: リージョンから離れた大都市圏にコンピュート・ストレージを配置し、一桁ミリ秒の低レイテンシーを提供。
- **AWS Outposts**: AWS の物理ハードウェアをオンプレミスのデータセンター内に設置し、一貫したハイブリッド体験を提供。

### 3.2 AWS へのアクセス・デプロイ手段
- **AWS マネジメントコンソール**: ブラウザベースの GUI。
- **AWS CLI**: コマンドラインからの自動化・スクリプト操作。
- **AWS SDK**: Python・Java・JavaScript 等のプログラムコードから AWS API を呼び出し。
- **Infrastructure as Code (IaC)**: **AWS CloudFormation**（YAML/JSON テンプレートでリソースを自動構築・再現）。

### 3.3 コンピューティング（Compute / Containers / Serverless）
- **Amazon EC2**: クラウド上の仮想サーバー（IaaS）。インスタンスファミリー（汎用 `T/M`、コンピューティング最適化 `C`、メモリ最適化 `R`、ストレージ最適化 `I/D`、高速コンピューティング `P/G`）を用途別に選択。
- **Amazon EC2 Auto Scaling / AWS Auto Scaling**: 需要に応じてインスタンス数を自動的にスケールアウト（増加）/ スケールイン（減少）。
- **Elastic Load Balancing (ELB)**: トラフィックを複数ターゲットへ自動分散（ALB: HTTP/S L7、NLB: TCP/UDP L4、GWLB: L3 アプライアンス向け）。
- **AWS Lambda**: サーバー管理不要でコードを実行する**サーバーレスコンピューティング**（イベント駆動、実行時間とリクエスト数に応じた従量課金）。
- **AWS Elastic Beanstalk**: コードをアップロードするだけで Web アプリの基盤（EC2・ELB・Auto Scaling 等）を自動構築する PaaS。
- **Amazon Lightsail**: 定額料金で簡単に仮想サーバー・DB・Web サイトを立ち上げられる初心者・小規模向けサービス。
- **AWS Batch**: 大規模なバッチ処理ジョブを自動プロビジョニングして実行。
- **コンテナサービス**:
  - **Amazon ECR**: Docker コンテナイメージのマネージドレジストリ。
  - **Amazon ECS**: AWS ネイティブのフルマネージドコンテナオーケストレーション。
  - **Amazon EKS**: フルマネージド Kubernetes サービス。
  - **AWS Fargate**: ECS / EKS 向けの**サーバーレス**コンテナ実行エンジン（EC2 サーバー管理不要）。

### 3.4 ストレージ（Storage）
| サービス | ストレージ種別 | 特徴・主なユースケース |
| --- | --- | --- |
| **Amazon S3** | オブジェクトストレージ | 実質無制限の容量、99.999999999%（11 9s）の耐久性。静的 Web ホスティング、データレイク、バックアップ。用途別のストレージクラス（Standard / Intelligent-Tiering / Standard-IA / One Zone-IA / Glacier Instant Retrieval / Glacier Flexible Retrieval / Glacier Deep Archive） |
| **Amazon EBS** | ブロックストレージ | EC2 インスタンスにアタッチする仮想ハードディスク（単一 AZ 内）。OS ルートボリュームや DB 用。スナップショットは S3 に増分保存 |
| **Amazon EFS** | ファイルストレージ（NFS） | 複数の Linux EC2 インスタンスから同時マウント可能なマネージド共有ファイルシステム（自動伸縮、マルチ AZ） |
| **Amazon FSx** | ファイルストレージ | Windows 向け（FSx for Windows File Server / SMB）、HPC 向け（FSx for Lustre）、NetApp ONTAP、OpenZFS をフルマネージドで提供 |
| **AWS Storage Gateway** | ハイブリッドストレージ | オンプレミス環境と AWS ストレージ（S3 等）をシームレスに接続（File / Volume / Tape Gateway） |
| **AWS Backup** | バックアップ管理 | EC2・EBS・RDS・DynamoDB・EFS・S3 等のバックアップを一元管理・自動化 |
| **AWS Elastic Disaster Recovery** | ディザスタリカバリ | オンプレミスやクラウドのサーバーを AWS へ継続レプリケートし、災害時に迅速復旧（旧 CloudEndure DR） |

### 3.5 データベース（Database）
- **Amazon RDS**: リレーショナル DB（MySQL、PostgreSQL、MariaDB、Oracle、SQL Server、Aurora）のマネージドサービス。**Multi-AZ**（高可用性・自動フェイルオーバー）と**リードレプリカ**（読み取り性能向上）に対応。
- **Amazon Aurora**: MySQL / PostgreSQL 互換の AWS 独自クラウドネイティブ RDB。標準 MySQL の最大 5 倍、PostgreSQL の最大 3 倍の性能と高い耐障害性（3 AZ に 6 コピー）。サーバーレス版（Aurora Serverless）あり。
- **Amazon DynamoDB**: フルマネージドのサーバーレス **NoSQL**（キーバリュー＆ドキュメント）データベース。あらゆる規模で一桁ミリ秒の超低レイテンシーを実現。
- **Amazon ElastiCache**: フルマネージドのインメモリキャッシュ（Redis / Memcached）。頻繁に参照されるデータをキャッシュして DB 負荷を軽減。
- **Amazon Redshift**: ペタバイト規模のデータウェアハウス（OLAP・BI 分析向け）。
- **専用 NoSQL DB**:
  - **Amazon DocumentDB**: MongoDB 互換のドキュメント DB。
  - **Amazon Neptune**: SNS やレコメンデーション向けのグラフ DB。

### 3.6 ネットワーキングとコンテンツ配信（Networking & Content Delivery）
- **Amazon VPC**: AWS 内に作成する論理的に分離された仮想ネットワーク。パブリックサブネット（インターネットゲートウェイ経由で外部接続可能）とプライベートサブネット（NAT ゲートウェイ経由でアウトバウンドのみ接続等）を設計。
  - **セキュリティグループ**: インスタンスレベルの**ステートフル**な仮想ファイアウォール（許可ルールのみ）。
  - **ネットワーク ACL (NACL)**: サブネットレベルの**ステートレス**なファイアウォール（許可・拒否ルール両方対応）。
- **Amazon Route 53**: 高可用性なマネージド DNS サービス（ドメイン登録、DNS ルーティング、ヘルスチェック）。
- **Amazon CloudFront**: 世界中のエッジロケーションからコンテンツをキャッシュ配信する CDN サービス。
- **AWS Global Accelerator**: AWS グローバルネットワーク（バックボーン）と 2 つの静的 Anycast IP を用いてユーザーからアプリへの通信を高速化。
- **AWS Site-to-Site VPN**: オンプレミスと VPC をインターネット経由の暗号化トンネル（IPsec）で接続。
- **AWS Client VPN**: リモートワーカーの端末から AWS / オンプレミスへ安全に接続するマネージド OpenVPN。
- **AWS Direct Connect**: オンプレミスと AWS をインターネットを経由せず**専用線**で直接接続（高帯域・安定・低レイテンシー）。
- **AWS Transit Gateway**: 多数の VPC とオンプレミスネットワークをハブ＆スポーク型で一元接続。
- **AWS PrivateLink**: パブリックインターネットを経由せず、VPC と AWS サービス / 他社サービスをプライベート接続。
- **Amazon API Gateway**: REST / HTTP / WebSocket API の作成・公開・保護・管理を行うフルマネージドサービス。

### 3.7 管理・ガバナンス・監視（Management & Governance）
- **Amazon CloudWatch**: メトリクス監視、ログ収集（CloudWatch Logs）、しきい値アラーム（CloudWatch Alarms）、ダッシュボードを提供するパフォーマンス監視サービス。
- **AWS CloudTrail**: API 操作履歴・監査ログ（ガバナンス・セキュリティ監査）。
- **AWS Trusted Advisor**: コスト最適化、パフォーマンス、セキュリティ、耐障害性、サービス制限の 5 カテゴリで AWS ベストプラクティスに沿った推奨事項を提示。
- **AWS Systems Manager (SSM)**: EC2 やオンプレミスサーバーの運用管理（パッチ適用、Session Manager による SSH 不要接続、Parameter Store での設定管理）。
- **AWS Health Dashboard**: AWS の障害情報や自アカウントに影響する計画メンテナンスを通知。
- **AWS Service Catalog**: 承認済み IT サービス（CloudFormation テンプレート）のカタログ管理。
- **AWS Compute Optimizer**: 機械学習で EC2・EBS・Lambda・ECS の最適なサイズ（ライトサイジング）を推奨。
- **AWS License Manager**: ソフトウェアライセンスの利用状況を管理・追跡。
- **Service Quotas**: AWS サービスの利用上限（クォータ）の確認および引き上げ申請。
- **AWS Well-Architected Tool**: Well-Architected フレームワークの 6 つの柱に沿ってワークロードを評価・改善。

### 3.8 分析・アプリケーション統合・開発者ツール・AI/ML・その他
- **データ分析（Analytics）**:
  - **Amazon Athena**: S3 上のデータに標準 SQL で直接クエリできるサーバーレス分析サービス。
  - **AWS Glue**: サーバーレスの ETL（抽出・変換・ロード）およびデータカタログサービス。
  - **Amazon EMR**: Apache Spark / Hadoop 等のマネージドビッグデータ処理クラスター。
  - **Amazon Kinesis**: リアルタイムストリーミングデータの取り込み・処理（Data Streams / Video Streams、および名称変更された **Amazon Data Firehose** / **Amazon Managed Service for Apache Flink**）。
  - **Amazon OpenSearch Service（旧 Amazon Elasticsearch Service）**: 全文検索・ログ分析・可視化。
  - **Amazon Quick（旧 Amazon QuickSight）**: サーバーレスの BI・ダッシュボード可視化サービス。
- **アプリケーション統合（Application Integration）**:
  - **Amazon SQS**: システム間を疎結合にするマネージドメッセージキュー（プル型）。
  - **Amazon SNS**: トピック経由でメール・SMS・Lambda・SQS 等へ一斉配信する通知サービス（プッシュ型 / Pub-Sub）。
  - **Amazon EventBridge（旧 Amazon CloudWatch Events）**: AWS サービスや SaaS からのイベントをルーティングするサーバーレスイベントバス。
  - **AWS Step Functions**: 複数の AWS サービスをステートマシンとして連携させるワークフローオーケストレーション。
- **移行・転送（Migration & Transfer）**:
  - **AWS Application Migration Service (AWS MGN)**: サーバーのリフト＆シフト移行。
  - **AWS DMS / AWS SCT**: データベースの最小ダウンタイム移行と異種 DB 間のスキーマ変換。
  - **AWS Migration Hub / Application Discovery Service / Migration Evaluator**: 移行計画・オンプレミス資産調査・TCO 試算・進捗一元管理。
  - **AWS Snow Family（Snowball Edge 等）**: オフラインの大容量物理データ転送デバイス。
- **AI / 機械学習（Machine Learning）**:
  - **Amazon SageMaker AI（旧 Amazon SageMaker）**: 機械学習モデルの構築・トレーニング・デプロイ基盤。
  - **Amazon Q**: 業務支援・開発支援を行う生成 AI アシスタント。
  - **Amazon Rekognition**（画像・動画認識）、**Amazon Comprehend**（自然言語処理・感情分析）、**Amazon Textract**（文書・表からのデータ抽出）、**Amazon Transcribe**（音声→テキスト）、**Amazon Polly**（テキスト→音声）、**Amazon Translate**（多言語翻訳）、**Amazon Lex**（チャットボット構築）。
- **開発者ツール / ビジネスアプリ / EUC / IoT**:
  - **AWS CodeBuild**（ビルド＆テスト）、**AWS CodePipeline**（CI/CD パイプライン）、**AWS X-Ray**（分散トレーシング・デバッグ）、**AWS Amplify**（Web/モバイルアプリ開発基盤）。
  - **Amazon Connect**（クラウドコンタクトセンター）、**Amazon SES**（メール送受信サービス）。
  - **Amazon WorkSpaces**（仮想デスクトップ DaaS）、**Amazon AppStream 2.0**（アプリストリーミング）、**Amazon WorkSpaces Secure Browser**（安全なブラウザ環境）。
  - **AWS IoT Core**（IoT デバイスとクラウドの安全な接続）。

---

## Domain 4: Billing, Pricing, and Support

採点対象コンテンツの **12%** を占める分野です。料金体系、コスト管理ツール、サポートプラン、技術リソースを正確に区別することが得点源になります。

### 4.1 AWS 料金の基本原則と購入オプション
- **課金の 3 大要素**: **コンピューティング**、**ストレージ**、**アウトバウンドデータ転送**（インターネットから AWS へのインバウンド転送と、同一 AZ 内のデータ転送は原則無料）。
- **AWS 無料利用枠（Free Tier）**:
  - **常に無料（Always Free）**: Lambda（月 100 万リクエスト）、DynamoDB（25GB）等。
  - **12 か月間無料（12 Months Free）**: 新規アカウント作成後 12 か月間の EC2・S3・RDS 等。
  - **無料トライアル（Trials）**: 有効化後の短期トライアル（GuardDuty、Inspector 等）。
- **EC2 購入オプションの比較**:
  - **オンデマンド（On-Demand）**: 長期契約なし・秒/時間単位の従量課金。短期的・予測不能なワークロード向け。
  - **Savings Plans**: 1 年または 3 年の一定利用額（$/時間）コミットで最大 72% 割引。Compute Savings Plans は EC2・Fargate・Lambda を横断して柔軟に適用可能。
  - **リザーブドインスタンス（RI）**: 1 年または 3 年契約で最大 72% 割引（支払いオプション：全額前払い ＞ 一部前払い ＞ 前払いなし の順で割引率が高い）。
  - **スポットインスタンス（Spot）**: 余剰キャパシティを最大 90% 割引で利用。2 分前通知で中断され得るため、バッチ処理やステートレスな処理向け。
  - **Dedicated Hosts / Dedicated Instances**: 物理サーバー専有（BYOL ライセンスや厳格なコンプライアンス向け）。
  - **On-Demand Capacity Reservations**: 特定 AZ のキャパシティを確実に確保。

### 4.2 請求・予算・コスト管理ツール
| ツール | 役割・試験での見分け方 |
| --- | --- |
| **AWS Pricing Calculator** | 導入**前**にワークロードの構成から月額見積もりを試算する無料 Web ツール |
| **AWS Cost Explorer** | 過去（最大 13 か月）のコスト・使用量をグラフで**可視化・分析**し、今後最大 12 か月の予測や RI / Savings Plans の推奨を表示 |
| **AWS Budgets** | コスト・使用量・RI/SP 使用率に対して**しきい値（予算）を設定し、超過/予測超過時にアラート通知や自動アクション**を実行 |
| **AWS Cost and Usage Report (CUR)** | 最も詳細で包括的な請求・使用量データを S3 へ出力（Athena や Quick で詳細分析） |
| **AWS Organizations（一括請求 / Consolidated Billing）** | 複数アカウントの請求を 1 つに統合し、**ボリュームディスカウントの合算**や **RI / Savings Plans 割引のアカウント間共有**を実現 |
| **コスト配分タグ（Cost Allocation Tags）** | リソースに部門・プロジェクト等のタグを付与し、請求レポート上でコストを分類・配賦 |
| **AWS Marketplace** | サードパーティ製ソフトウェアや SaaS を検索・購入・デプロイできるデジタルカタログ（AWS 請求書に統合） |

### 4.3 AWS サポートプランと技術リソース
- **AWS サポートプラン**:
  - **Basic Support（無料）**: 全アカウント標準。24時間365日のカスタマーサービス（請求・アカウント関連）、ドキュメント、AWS re:Post、AWS Health Dashboard、Trusted Advisor の基本チェックのみ。技術サポート（ケース起票）は不可。
  - **AWS Business Support+ / Business Support**: 本番ワークロード向け。24時間365日の技術サポート（メール・チャット・電話）、Trusted Advisor のフルチェック、AWS Health API アクセス。
  - **AWS Enterprise Support / AWS Unified Operations**: ミッションクリティカルな大規模本番環境向け。専任の **テクニカルアカウントマネージャー（TAM）**、コンシェルジュサポートチーム、インフラストラクチャイベント管理（IEM）、ビジネスクリティカル障害時の **15 分以内応答**。
  > *注記*: 試験ガイドや旧教材では従来の 4 プラン（**Basic / Developer / Business / Enterprise On-Ramp / Enterprise**）として出題・言及されることもあります。特に **Developer**（営業時間内のメール技術サポート、本番障害対応なし）、**Business**（24/7 技術サポート・Trusted Advisor フルチェック）、**Enterprise**（専任 TAM・15 分以内応答・コンシェルジュ）の境界を押さえておくと万全です。
- **AWS 技術リソース・支援組織**:
  - **AWS ナレッジセンター / AWS re:Post**: 公式 FAQ・トラブルシューティング記事およびコミュニティ Q&A。
  - **AWS Prescriptive Guidance**: AWS とパートナーによる移行・モダナイゼーションの実践的ガイダンス。
  - **AWS Professional Services**: AWS の専門コンサルタントによる導入・移行支援。
  - **AWS パートナーネットワーク（APN）**: 独立系ソフトウェアベンダー（ISV）やシステムインテグレーター（SI）による導入支援・ソリューション提供。
  - **AWS Trust & Safety チーム**: AWS リソースの不正利用（スパム、ポートスキャン、攻撃元等）を通報・対処する窓口。

---

## Service Name Changes and Deprecation Tracking

過去の教材・問題集と現行の AWS 公式試験ガイド（CLF-C02 v1.3、2026年10月29日改訂）との対応を把握できるよう、主なサービス名称変更・後継・試験範囲の変更をトラッキングしています。

### サービス名称変更（リブランド）
| 旧名称 | 現名称（CLF-C02 準拠） | 備考 |
| --- | --- | --- |
| Amazon Elasticsearch Service | **Amazon OpenSearch Service** | 全文検索・ログ分析サービス |
| Amazon CloudWatch Events | **Amazon EventBridge** | イベントバス・スケジューラ |
| AWS Single Sign-On (AWS SSO) | **AWS IAM Identity Center** | マルチアカウント・SaaS 向け SSO |
| Amazon Kinesis Data Firehose | **Amazon Data Firehose** | ストリーミングデータのニアリアルタイム配信 |
| Amazon Kinesis Data Analytics | **Amazon Managed Service for Apache Flink** | ストリーミングデータのリアルタイム分析 |
| Amazon QuickSight | **Amazon Quick** | 試験ガイド上で Amazon Quick として記載 |
| Amazon SageMaker | **Amazon SageMaker AI** | 試験ガイド上で Amazon SageMaker AI として記載 |
| Amazon WorkSpaces Web | **Amazon WorkSpaces Secure Browser** | 安全なクラウドブラウザ環境 |
| CloudEndure Migration / AWS SMS | **AWS Application Migration Service (AWS MGN)** | サーバーのリフト＆シフト移行 |
| CloudEndure Disaster Recovery | **AWS Elastic Disaster Recovery** | 継続レプリケーション型 DR |
| Amazon S3 Glacier | **Amazon S3 Glacier Flexible Retrieval** | Instant / Flexible / Deep Archive の 3 階層へ整理 |

### サポートプラン・試験範囲の変更トラッキング
| 項目 | 変更内容・備考 |
| --- | --- |
| **AWS サポートプラン表記** | 最新の CLF-C02 試験ガイドでは `Basic Support` / `AWS Business Support+` / `AWS Enterprise Support` / `AWS Unified Operations` として記載（従来の Basic / Developer / Business / Enterprise On-Ramp / Enterprise の概念と併せて理解しておくと安全） |
| **2026年10月29日改訂 (v1.3)** | 試験対象外リストから廃止済みサービス（Amazon Elastic Transcoder、AWS Elemental MediaStore、Amazon Lookout for Metrics、Amazon Lumberyard、Amazon Monitron、AWS Panorama、AWS RoboMaker、Amazon WorkDocs）を削除 |
| **試験言語の変更** | ドイツ語・イタリア語版の CLF-C02 は 2026年12月31日をもって終了（日本語・英語等は継続提供） |
