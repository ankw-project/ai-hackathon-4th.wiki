## プロジェクトの技術構成

## 使用技術

| カテゴリ | 技術 |
|---------|------|
| Frontend | Next.js 16 (App Router), React 19, TypeScript |
| Backend | FastAPI, Python 3.12, Pydantic |
| AI | Vertex AI (gemini-3-preview, gemini-2.5-flash-image) |
| Database | Cloud SQL (PostgreSQL), SQLAlchemy, Alembic |
| Storage | Cloud Storage |
| Queue | Cloud Tasks |
| Infrastructure | Cloud Run, Secret Manager, Artifact Registry |
| Map | Google Maps JavaScript API, Places API |
| Testing | pytest, Vitest |
| CI/CD | GitHub Actions |

## システムアーキテクチャ

<img width="1401" height="584" alt="image" src="https://github.com/user-attachments/assets/31796bc4-4ebb-4079-b8f3-c67415789343" />

Frontend（Next.js 16）とBackend（FastAPI）はそれぞれCloud Runにデプロイしています。

BackendはVertex AI（gemini-3-preview）で旅行ガイドと振り返りパンフレットを生成し、スポット画像はgemini-2.5-flash-imageで生成します。

データはCloud SQLに永続化し、画像はCloud Storageに保存します。スポット画像の生成はCloud Tasks経由で非同期に実行されます。

他にも記載はありませんが、フロントエンドからMaps JavaScript API とその Places Library を使って地図とスポット情報を取得しています。

## 技術的な工夫

### エージェント構成

各機能はそれぞれ独立したエージェントとして実装しており、Google SearchやCloud Storageなどのツールを組み合わせて動作します。

<img width="1397" height="671" alt="image" src="https://github.com/user-attachments/assets/cd05a9cd-f877-4a5d-8ad6-e0d4d377fde0" />

### 2段階のガイド生成

旅行ガイドの生成は、2つのステップに分けて実行しています。

1. **事実抽出（Step A）**: Google Search groundingを有効にして、目的地とスポットに関する歴史的事実を収集します。Web検索結果に基づく情報収集により、ハルシネーションを抑制します
2. **ガイド構築（Step B）**: 収集した事実をもとに、構造化出力（JSON Schema）でガイドを生成します。年表・スポット詳細・チェックポイントを型安全に出力させることで、データ品質を担保します

この2段階構成により、「情報の正確性」と「出力の構造化」を両立しています。

### Google Search groundingによるハルシネーション対策

Gemini APIのGoogle Search grounding機能を活用し、Web上の情報源に基づいた回答を生成します。生成結果にはgroundingメタデータ（情報源URL、検索クエリ）が付与されるため、情報の出典を追跡できます。

### 構造化出力（JSON Schema）による品質保証

Gemini APIの構造化出力機能を使い、Pydanticモデルで定義したJSON Schemaに沿った出力を強制しています。フィールドの制約（最小文字数、最小項目数など）をバリデーションで検証することで、出力品質を安定させています。

### 非同期ジョブキューによるスポット画像生成

スポット画像の生成は、ガイド生成とは独立した非同期ジョブとして実行しています。

- **ローカル開発**: DBベースのジョブキューと専用ワーカーで処理
- **本番環境**: Cloud Tasksでタスクをディスパッチし、専用のCloud Runサービスで処理

PostgreSQLの`FOR UPDATE SKIP LOCKED`による排他制御で、複数ワーカーの並列実行にも対応しています。画像生成の失敗がガイド生成の成功に影響しない設計としています。

### DDD + クリーンアーキテクチャ

バックエンドはDDD（Domain-Driven Design）とクリーンアーキテクチャに基づいて設計しています。

- **Domain層**: ビジネスロジックとエンティティ（TravelPlan、TravelGuide、Reflection）
- **Application層**: ユースケースとポート（IAIService、IImageGenerationService）
- **Infrastructure層**: 外部サービスとの接続（Gemini、Cloud Storage、Cloud Tasks）
- **Interface層**: APIエンドポイントとスキーマ

依存性の方向を内側（Domain）に向けることで、AIサービスやストレージの差し替えが容易な構造にしています。

## 今後の展望

- **ユーザー認証**: 個人の旅行履歴を蓄積し、過去の旅行との関連づけを可能にする
- **多言語対応**: 海外の歴史スポットにも対応し、訪日外国人の利用もサポートする
- **旅行シェアリング**: 生成したガイドやパンフレットを他のユーザーと共有できるようにする