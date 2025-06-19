# プロジェクト要件書/仕様書：ドライブルート共有SNS

## 1. プロジェクト概要

本プロジェクトは、ドライブルートや観光情報を共有するSNSアプリケーションのバックエンドAPIを提供します。ドライブ愛好家がルートを共有し、他のユーザーがそれを活用できる交流プラットフォームを目指します。

## 2. 機能要件

### 2.1 投稿(Post)機能
- ドライブルート投稿の作成 ✅
- 投稿の詳細取得 ✅
- 投稿一覧の取得（ページネーション対応）
- 投稿の更新
- 投稿の削除
- 投稿の検索・フィルタリング（地域、距離、人気度など）

### 2.2 ユーザー(User)機能
- ユーザー登録
- ユーザー認証（ログイン/ログアウト）
- ユーザープロフィール取得/更新
- フォロー/フォロワー管理
- ユーザーの投稿一覧取得

### 2.3 マップ連携機能
- 投稿へのルート情報追加（GPSデータ）
- Google Maps連携ボタン
- 位置情報の保存と表示

### 2.4 メディア機能
- 写真のアップロード/表示
- 複数写真の管理

### 2.5 インタラクション機能
- いいね機能
- コメント機能
- 投稿の共有機能

## 3. 非機能要件

### 3.1 セキュリティ
- アクセス制限（認証・認可）
- データ検証
- CSRF対策

### 3.2 パフォーマンス
- 画像の最適化
- API応答速度の最適化

### 3.3 技術スタック
- バックエンド: Python, Flask
- フロントエンド: TypeScript, React
- AI/NLP: LangChain
- データベース: SQLite（開発）、PostgreSQL（将来的な本番用）

## 4. データモデル

### 4.1 User (ユーザー)
```
id: Integer (主キー)
username: String (必須、一意)
email: String (必須、一意)
password_hash: String (必須)
profile_image_url: String
bio: String
created_at: DateTime
updated_at: DateTime
```

### 4.2 Post (投稿)
```
id: Integer (主キー)
title: String (必須)
content: String (必須)
user_id: Integer (外部キー -> User)
route_data: JSON (ドライブルート情報)
location_name: String (場所の名称)
address: String (住所情報)
created_at: DateTime
updated_at: DateTime
```

### 4.3 PostImage (投稿画像)
```
id: Integer (主キー)
post_id: Integer (外部キー -> Post)
image_url: String (必須)
caption: String
created_at: DateTime
```

### 4.4 Comment (コメント)
```
id: Integer (主キー)
content: String (必須)
post_id: Integer (外部キー -> Post)
user_id: Integer (外部キー -> User)
created_at: DateTime
updated_at: DateTime
```

### 4.5 Like (いいね)
```
id: Integer (主キー)
post_id: Integer (外部キー -> Post)
user_id: Integer (外部キー -> User)
created_at: DateTime
```

### 4.6 Follow (フォロー関係)
```
id: Integer (主キー)
follower_id: Integer (外部キー -> User)
followed_id: Integer (外部キー -> User)
created_at: DateTime
```

## 5. API仕様

### 5.1 認証API
- ユーザー登録 (POST /auth/register)
- ログイン (POST /auth/login)
- ログアウト (POST /auth/logout)

### 5.2 ユーザーAPI
- ユーザー情報取得 (GET /users/{user_id})
- ユーザー情報更新 (PUT /users/{user_id})
- フォローする (POST /users/{user_id}/follow)
- フォロー解除 (DELETE /users/{user_id}/follow)

### 5.3 投稿API
- 投稿作成 (POST /posts/)
- 投稿詳細取得 (GET /posts/{post_id})
- 投稿更新 (PUT /posts/{post_id})
- 投稿削除 (DELETE /posts/{post_id})
- 投稿一覧取得 (GET /posts/)
- ユーザー投稿一覧 (GET /users/{user_id}/posts)

### 5.4 コメントAPI
- コメント追加 (POST /posts/{post_id}/comments)
- コメント一覧取得 (GET /posts/{post_id}/comments)
- コメント削除 (DELETE /comments/{comment_id})

### 5.5 いいねAPI
- いいね追加 (POST /posts/{post_id}/likes)
- いいね解除 (DELETE /posts/{post_id}/likes)
- いいね一覧取得 (GET /posts/{post_id}/likes)

## 6. 開発計画

### フェーズ1（現在）
- データベースモデル拡張
- 基本的な投稿CRUD操作の完成

### フェーズ2
- ユーザー認証システム実装
- 投稿一覧・検索機能
- 画像アップロード機能

### フェーズ3
- マップ連携機能
- いいね・コメント機能
- フォロー機能

### フェーズ4
- LangChainを活用した投稿推薦機能
- UIの洗練
- パフォーマンス最適化

## 7. モデル設計の見直しポイント

- `Post`モデルに`route_data`フィールドを追加し、ドライブルート情報をJSON形式で保存
- `PostImage`モデルを作成し、一つの投稿に複数の画像を関連付け可能に
- `location_name`と`address`フィールドを追加し、場所情報を管理
- フォロー関係を表現する`Follow`モデルの追加

現在の設計をこれらの要件に合わせて拡張することで、ドライブルート共有SNSの機能を実現できます。