# アーキテクチャ設計書 — 脳内ゴミ箱（Trashing Mind）

## 1. 全体像

フロントの破壊体験（カタルシス）はそのままに、**書いた内容をDBへ保存し、管理者がメンタルケアの観点で参照・活用**する。
フロントエンド SPA ＋ Laravel API ＋ PostgreSQL の3層を Docker Compose で構成する。

```mermaid
flowchart LR
    FE["Frontend<br/>React SPA + Matter.js"]
    API["Backend API<br/>Laravel + Sanctum"]
    DB[("PostgreSQL")]
    ML["メンタルケア分析<br/>集計 / AI / 通知"]

    FE <-->|"HTTPS / JSON<br/>Sanctum認証"| API
    API <-->|SQL| DB
    API -.->|将来| ML
```

## 2. 技術スタック

### 2.1 フロントエンド
| 分類 | 技術 | 理由 |
|------|------|------|
| 言語 | TypeScript | 型安全・実装力アピール |
| ビルド | Vite | 高速開発・軽量バンドル |
| UI | React 18 | 宣言的UI・コンポーネント分割 |
| 物理演算 | Matter.js | 落下・衝突・積み上げを軽量に実現 |
| 描画 | Canvas + CSS Animations | オブジェクト描画・破壊演出 |
| 状態管理 | Zustand（軽量ストア） | セッション状態・カウンター |
| 通信 | Axios / Fetch | Laravel API 呼び出し |
| 音（拡張） | Web Audio / SpeechSynthesis | 効果音・ねぎらいボイス |

### 2.2 バックエンド
| 分類 | 技術 | 理由 |
|------|------|------|
| フレームワーク | **Laravel 11**（PHP 8.3） | 要望採用。認証・ORM・バリデーションが充実 |
| 認証 | **Laravel Sanctum（Bearer トークン）** | `createToken` で発行し `Authorization: Bearer` で送る |
| ORM | Eloquent | モデル定義・リレーション・マイグレーション |
| DB | **PostgreSQL 16** | Laravel対応。堅牢・拡張性が高く、将来の分析／JSON活用にも強い |
| API | RESTful JSON API | フロントとの疎結合 |
| キャッシュ/キュー（拡張） | Redis | 集計・通知の非同期処理 |

### 2.3 インフラ
| 分類 | 技術 |
|------|------|
| コンテナ | Docker / Docker Compose |
| Web/配信 | Nginx（静的フロント＋APIリバースプロキシ） |
| PHP実行 | PHP-FPM |
| 環境 | frontend / api / db（+ 拡張で redis） |

## 3. コンテナ構成（Docker Compose）

```mermaid
flowchart LR
    Browser(("ブラウザ"))
    subgraph Compose["Docker Compose"]
        direction LR
        FE["frontend<br/>Nginx + 静的dist<br/>(Vite build)"]
        API["api<br/>Nginx + PHP-FPM<br/>Laravel"]
        DB[("db<br/>PostgreSQL 16<br/>volume永続")]
        Redis[("redis<br/>キャッシュ / キュー")]
    end
    Browser --> FE
    FE -->|/api/* プロキシ| API
    API -->|SQL| DB
    API -.->|拡張| Redis
```

- 開発時は Vite dev server ＋ `php artisan serve` でも可。
- 本番は Vite で静的ビルドし Nginx 配信、`/api/*` を Laravel へプロキシ。

## 4. レイヤー / 責務

### 4.1 フロントエンド

| レイヤー | 責務 |
|----------|------|
| UI Layer (React) | 一般: 入力・ボタン・ゴミ箱・設定・利用目的通知／管理: ユーザー管理・テキスト参照 |
| Physics Layer (Matter.js) | 重力・衝突・ドラッグ・ゴミ箱センサー |
| Render Layer (Canvas) | オブジェクト描画・パーティクル破壊演出 |
| State Store (Zustand) | セッション状態・カウンター・認証状態 |
| API Client | Laravel API 呼び出し（保存・履歴取得・削除） |
| Persistence(local) | 破壊数カウンター等の軽量ローカルキャッシュ |
| Effect Layer(任意) | 効果音・音声合成 |

### 4.2 バックエンド（Laravel）

| レイヤー | 責務 |
|----------|------|
| Routes (`routes/api.php`) | エンドポイント定義（Sanctum認証ミドルウェア） |
| Controller | リクエスト受付・レスポンス整形 |
| FormRequest | 入力バリデーション |
| Service | ドメインロジック（保存・集計・削除） |
| Model (Eloquent) | User(role) / TrashEntry / EmotionTag / UserSetting |
| Migration / Seeder | スキーマ定義・感情マスタ・管理者初期アカウント |
| Middleware / Gate / Policy | ロール認可（`role:admin`）、本人設定のみ操作可 |

## 5. API 設計（概要）

Base: `/api`　認証: Laravel Sanctum（Bearer トークン）　認可: ロール（admin/user）で分岐

| メソッド | パス | 説明 | 権限 |
|----------|------|------|------|
| POST | `/auth/login` | ログイン（トークン発行） | 公開 |
| POST | `/auth/logout` | ログアウト | 認証 |
| GET | `/me` | ログインユーザー情報（ロール含む） | 認証 |
| **一般ユーザー** | | | |
| POST | `/trash-entries` | 入力テキストを保存（ぶちまけ時） | user |
| PATCH | `/trash-entries/{id}` | 破壊方法等の付随情報更新 | user（本人分） |
| GET | `/settings` / PATCH `/settings` | 効果音・エフェクト等の設定 | user（本人分） |
| **管理者** | | | |
| GET | `/admin/users` | 一般ユーザー一覧・検索 | admin |
| POST | `/admin/users` | ユーザー登録 | admin |
| PATCH | `/admin/users/{id}` | ユーザー編集（ロール・有効/停止） | admin |
| GET | `/admin/trash-entries` | 入力テキスト一覧（ユーザー/期間/感情フィルタ） | admin |
| GET | `/admin/trash-entries/{id}` | テキスト詳細 | admin |
| GET | `/admin/stats/summary` | 感情傾向サマリ（メンタルケア・拡張） | admin |

> 一般ユーザーには自分の記録を**取得・削除するAPIを提供しない**（捨てているため参照不要）。
> 認可は Laravel の Gate / Policy とロールミドルウェア（例：`role:admin`）で実装する。

### 5.1 保存リクエスト例
```
POST /api/trash-entries
{
  "content": "今日の会議がしんどい",
  "emotion": "anger",          // 任意: anxiety|anger|sadness|apathy|other
  "intensity": 3,               // 任意: 1..5
  "destroyed_by": "explode",    // trashcan|explode
  "shape": "paper"              // paper|rock
}
→ 201 Created { "id": ..., "created_at": ... }
```

## 6. データフロー（主要シナリオ）

### 6.1 ぶちまける（一般ユーザー）
```mermaid
sequenceDiagram
    actor U as 一般ユーザー
    participant FE as Frontend
    participant API as Laravel
    participant DB as PostgreSQL
    U->>FE: 入力 + ぶちまける
    Note over FE: 初回は利用目的の通知(S-02)
    FE->>API: POST /trash-entries (content, emotion...)
    API->>API: user認可・バリデーション
    API->>DB: TrashEntry保存 (本文暗号化)
    API-->>FE: 201 Created
    FE->>FE: オブジェクトを物理世界へ投下
```

### 6.2 破壊（D&D / 爆破）
```mermaid
flowchart TD
    A["ゴミ箱D&D or 爆破"] --> B["Physics: Body除去・Particle生成・シェイク"]
    B --> C["Front: カウンター+1<br/>(設定は本人分APIへ)"]
    C --> D{"任意: 破壊方法を記録に反映<br/>PATCH /trash-entries/{id}"}
    D --> E{"画面が空?"}
    E -->|Yes| F["「お疲れ様！」表示"]
    E -->|No| G["継続"]
```
> 破壊はあくまで**画面上の演出**。DB上の記録は残す（管理者のケア用途）。

### 6.3 テキスト参照（管理者）
```mermaid
sequenceDiagram
    actor A as 管理者
    participant FE as Frontend
    participant API as Laravel
    participant DB as PostgreSQL
    A->>FE: テキスト参照画面を開く
    FE->>API: GET /admin/trash-entries (ユーザー/期間/感情)
    API->>API: role:admin 認可
    API->>DB: 全ユーザー分を検索
    DB-->>API: 該当レコード
    API-->>FE: 一覧 (本文復号)
    FE->>A: 一覧・詳細表示 (拡張: 傾向サマリ)
```

### 6.4 ユーザー管理（管理者）
```mermaid
sequenceDiagram
    actor A as 管理者
    participant FE as Frontend
    participant API as Laravel
    participant DB as PostgreSQL
    A->>FE: ユーザー管理画面を開く
    FE->>API: GET/POST/PATCH /admin/users
    API->>API: role:admin 認可
    API->>DB: 一覧・登録・編集・有効/停止
    DB-->>API: 結果
    API-->>FE: 反映
```

## 7. ディレクトリ構成（案）

```
TrashingMind/
├─ docs/
├─ docker-compose.yml
├─ frontend/                       # React + Vite
│  ├─ src/
│  │  ├─ components/               # InputPanel, TrashCan, Settings, NoticeDialog(一般)
│  │  ├─ admin/                    # UserManagement, EntryList, EntryDetail(管理者)
│  │  ├─ physics/                  # Matter.js ラッパ
│  │  ├─ render/                   # Canvas / パーティクル
│  │  ├─ store/                    # Zustand
│  │  ├─ api/                      # Axios クライアント
│  │  ├─ types/                    # 型（model.md 準拠）
│  │  └─ styles/
│  ├─ index.html
│  └─ vite.config.ts
├─ backend/                        # Laravel
│  ├─ app/
│  │  ├─ Models/                   # User, TrashEntry, UserSetting
│  │  ├─ Http/Controllers/Api/
│  │  ├─ Http/Requests/
│  │  ├─ Policies/
│  │  └─ Services/
│  ├─ routes/api.php
│  ├─ database/migrations/
│  └─ config/
└─ infra/                          # Nginx 設定 / Dockerfile 群
```

## 8. セキュリティ / プライバシー

メンタルヘルスに関わる**センシティブ情報**を扱うため、下記を必須とする。

| 項目 | 方針 |
|------|------|
| 認証・認可 | Laravel Sanctum ＋ ロール（admin/user）。管理APIは `role:admin` のみ。記録はユーザーに紐付け。 |
| 参照制限 | 入力テキストの参照は管理者のみ。一般ユーザーは他人・自分の記録とも参照不可。 |
| 透明性 | 一般ユーザーに、記録され管理者が参照し得る旨を初回に明示（利用目的の通知）。 |
| 通信 | HTTPS 前提。 |
| 保管 | 本文カラムはアプリ層または DB で暗号化（`encrypted` cast 等）。 |
| 監査 | 管理者によるテキスト参照の閲覧ログを残す（拡張）。 |
| 最小化 | メンタルケアに不要な情報は集めない。 |
| CORS/CSRF | Sanctum の SPA 設定に従い適切に構成。 |

## 9. パフォーマンス方針
- フロント：オブジェクト上限（例30）、`requestAnimationFrame` で描画ループ一本化、パーティクル寿命管理。
- API：履歴はページング。集計はキャッシュ／キュー（Redis）で非同期化（拡張）。
- モバイルは物理精度・パーティクル数を段階的に軽量化。

## 10. 将来拡張（メンタルケア）
- 管理者向け：ユーザー別・期間別の感情タグ／強度の集計と傾向可視化。
- 落ち込み傾向を検知した際の、管理者へのアラートやケア対象者の抽出。
- AI（`Ai` ディレクトリ想定）による文章のトーン分析・要約で、管理者の把握を支援。
- 運用ポリシーに基づく監査ログ・アクセス制御の強化。
