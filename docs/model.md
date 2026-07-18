# モデル設計書 — 脳内ゴミ箱（Trashing Mind）

モデルは2種に分かれる。
1. **永続モデル（DB / PostgreSQL・Eloquent）** … 書いた内容を保存し、管理者がメンタルケアの観点で参照する。
2. **フロント揮発モデル（メモリ）** … 物理演算・破壊演出のための一時状態。

## 1. 永続モデル（DB）

### 1.1 ER 図

```mermaid
erDiagram
    users ||--o{ trash_entries : "posts"
    users ||--|| user_settings : "has"
    emotion_tags ||--o{ trash_entries : "categorizes"

    users {
        bigint id PK
        string name
        string email UK
        string password "hash"
        enum role "admin | user"
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }
    trash_entries {
        bigint id PK
        bigint user_id FK
        text content "encrypted"
        string emotion FK "nullable"
        smallint intensity "1..5, nullable"
        enum shape "paper | rock"
        enum destroyed_by "trashcan | explode, nullable"
        timestamp destroyed_at "nullable"
        timestamp created_at
        timestamp updated_at
    }
    emotion_tags {
        string code PK
        string label
        string emoji
        int sort_order
    }
    user_settings {
        bigint user_id PK "FK"
        boolean ask_emotion
        boolean sound_enabled
        boolean voice_enabled
        enum effect_level "low | mid | high"
        int total_destroyed
    }
```

> ロール: `admin` = ユーザー管理＋テキスト参照 / `user` = フロント操作のみ。

### 1.2 users（利用者）
Laravel 標準の users にロール・有効フラグを追加。

| カラム | 型 | 説明 |
|--------|----|------|
| id | bigint (PK) | ユーザーID |
| name | string | 表示名 |
| email | string (unique) | ログインID |
| password | string (hash) | パスワード |
| role | enum('admin','user') | 権限。admin=ユーザー管理＋テキスト参照、user=フロント操作のみ。既定 user |
| is_active | boolean | 有効/停止（管理者が無効化可能）。既定 true |
| created_at / updated_at | timestamp | 監査 |

- **管理者アカウント**は Seeder で初期投入する。
- 一般ユーザーは管理者が登録、または登録フローで作成（role=user）。

### 1.3 trash_entries（捨てたモヤモヤの記録）★中核
書き込んだ内容を保存する主テーブル。メンタルケア分析の元データ。

| カラム | 型 | 説明 |
|--------|----|------|
| id | bigint (PK) | 記録ID |
| user_id | bigint (FK→users) | 所有ユーザー |
| content | text（暗号化） | モヤモヤ本文（最大140字想定） |
| emotion | string(20) nullable | 感情コード（emotion_tags.code 参照） |
| intensity | smallint nullable | 感情の強さ 1..5 |
| shape | enum('paper','rock') | 具現化した見た目 |
| destroyed_by | enum('trashcan','explode') nullable | 破壊方法 |
| destroyed_at | timestamp nullable | 破壊した時刻（演出完了時刻） |
| created_at | timestamp | 記録日時（管理者参照の時系列キー） |
| updated_at | timestamp | 更新日時 |

- **暗号化**：`content` は Eloquent の `encrypted` cast またはDB暗号化で保護（センシティブ情報）。
- **インデックス**：`(user_id, created_at)`、`(user_id, emotion)`。
- **論理削除**：`SoftDeletes`（`deleted_at`）を採用し、削除の取り消し余地とデータ主権を両立（要件により物理削除も可）。
- **enum 型**：PostgreSQL では Laravel の `$table->enum()` は `varchar + CHECK 制約`として生成される（本書の `enum(...)` はその論理表現）。ネイティブ enum 型を使う場合は生マイグレーションで定義する。

### 1.4 emotion_tags（感情マスタ）
感情タグの選択肢。分析の軸になる。

| カラム | 型 | 説明 |
|--------|----|------|
| code | string(20) (PK) | 感情コード |
| label | string | 表示名 |
| emoji | string | 表示絵文字 |
| sort_order | int | 表示順 |

初期データ例：

| code | label | emoji |
|------|-------|-------|
| anxiety | 不安 | 😖 |
| anger | 怒り | 😠 |
| sadness | 悲しい | 😢 |
| apathy | 無気力 | 😑 |
| other | その他 | 🌀 |

### 1.5 user_settings（ユーザー設定）
一般ユーザーごとの体験設定・集計値。テキスト保存は本サービスの前提のため保存ON/OFFは持たない。

| カラム | 型 | 説明 |
|--------|----|------|
| user_id | bigint (PK/FK) | ユーザー |
| ask_emotion | boolean | 感情タグを毎回きくか |
| sound_enabled | boolean | 効果音ON/OFF |
| voice_enabled | boolean | ねぎらい音声ON/OFF |
| effect_level | enum('low','mid','high') | 破壊エフェクト強度 |
| total_destroyed | int | 累計破壊数 |
| created_at / updated_at | timestamp | 監査 |

## 2. Eloquent モデル定義（概念）

```php
// User.php
class User extends Authenticatable {
    protected $fillable = ['name','email','password','role','is_active'];
    public function trashEntries() { return $this->hasMany(TrashEntry::class); }
    public function setting()      { return $this->hasOne(UserSetting::class); }
    public function isAdmin(): bool { return $this->role === 'admin'; }
}

// TrashEntry.php
class TrashEntry extends Model {
    use SoftDeletes;
    protected $fillable = ['content','emotion','intensity','shape','destroyed_by','destroyed_at'];
    protected $casts = [
        'content'      => 'encrypted',   // 本文を暗号化
        'destroyed_at' => 'datetime',
        'intensity'    => 'integer',
    ];
    public function user()    { return $this->belongsTo(User::class); }
    public function emotionTag() { return $this->belongsTo(EmotionTag::class, 'emotion', 'code'); }
}

// EmotionTag.php
class EmotionTag extends Model {
    protected $primaryKey = 'code';
    public $incrementing = false;
    protected $keyType = 'string';
}

// UserSetting.php
class UserSetting extends Model {
    protected $primaryKey = 'user_id';
    public $incrementing = false;
    protected $fillable = ['ask_emotion','sound_enabled','voice_enabled','effect_level','total_destroyed'];
}
```

## 3. バリデーション（FormRequest 概念）

| フィールド | ルール |
|-----------|--------|
| content | required, string, max:140, trim後に非空 |
| emotion | nullable, exists:emotion_tags,code |
| intensity | nullable, integer, between:1,5 |
| shape | required, in:paper,rock |
| destroyed_by | nullable, in:trashcan,explode |

## 4. フロント揮発モデル（メモリ）

破壊体験のための一時状態。DBには保存しない（本文はAPI保存後、演出用にメモリ保持）。

### 4.1 TrashObject（物理オブジェクト）
```ts
type TrashShape = 'paper' | 'rock';
type TrashState = 'falling' | 'settled' | 'dragging' | 'destroyed';

interface TrashObject {
  id: string;              // フロント内一意ID
  entryId?: number;        // 保存ONなら対応する trash_entries.id
  text: string;            // 表示用本文
  displayText: string;     // 省略済みテキスト
  shape: TrashShape;
  bodyId: number;          // Matter.js Body 識別子
  state: TrashState;
  createdAt: number;
}
```

### 4.2 Session（画面セッション）
```ts
type SessionMode = 'input' | 'playing' | 'cleared';

interface Session {
  objects: TrashObject[];
  mode: SessionMode;
  showPraise: boolean;
  maxObjects: number;      // 例: 30
}
```

### 4.3 Particle（破片・描画専用）
```ts
interface Particle {
  id: string;
  x: number; y: number;
  vx: number; vy: number;
  rotation: number;
  size: number;
  color: string;
  life: number;            // 残り寿命。0以下で破棄
}
```

## 5. 物理ボディとのマッピング

| ドメイン | Matter.js |
|----------|-----------|
| TrashObject | Body（矩形/多角形） |
| 床・左右の壁 | 静的 Body |
| ゴミ箱ゾーン | センサー Body（isSensor, label:'trashcan'） |
| ドラッグ | MouseConstraint（タッチ対応） |

- 破壊判定：`collisionStart` で `trashcan` センサー接触を検知 → 破壊。

## 6. 状態遷移

### 6.1 TrashObject
```mermaid
stateDiagram-v2
    [*] --> falling : 生成
    falling --> settled : 着地
    settled --> dragging : 掴む
    dragging --> settled : 離す
    falling --> destroyed
    settled --> destroyed
    dragging --> destroyed : ゴミ箱 / 爆破
    destroyed --> [*] : Body除去・Particle生成
```

### 6.2 Session
```mermaid
stateDiagram-v2
    [*] --> input
    input --> playing : ぶちまける
    playing --> playing : 追加入力
    playing --> cleared : 全破壊
    cleared --> input : リセット / 再入力
```

## 7. 主要ドメイン操作

| 操作 | 層 | 権限 | 効果 |
|------|----|------|------|
| login / logout | API | 公開/認証 | 認証（Sanctum）、ロール判定 |
| saveEntry(content,emotion..) | API | user | trash_entries に保存（本文暗号化） |
| spawn(text) | Front | user | TrashObject・Body 生成、落下 |
| destroy(id) | Front | user | Body除去・Particle生成・カウンター+1 |
| explodeAll() | Front | user | 全破壊・シェイク演出 |
| updateSettings(...) | API | user（本人） | 効果音・エフェクト等の更新 |
| adminListUsers(filter) | API | admin | 一般ユーザー一覧・検索 |
| adminCreateUser / adminUpdateUser | API | admin | ユーザー登録・編集・有効/停止 |
| adminListEntries(filter) | API | admin | 全ユーザーの入力テキスト参照 |
| adminStatsSummary() | API | admin | 感情傾向サマリ（メンタルケア・拡張） |

> 一般ユーザーは自分の trash_entries を取得・削除する操作を持たない（捨てているため）。

## 8. プライバシー / 権限（モデル観点）
- 本文 `content` は暗号化して保存。必ずユーザーに紐付く。
- 参照できるのは **admin のみ**（Gate/Policy＋`role:admin`）。一般ユーザーは自他問わず参照不可。
- 一般ユーザーには、記録され管理者が参照し得る旨を初回に明示（透明性）。
- 管理者のテキスト参照には監査ログを残すことが望ましい（拡張）。
- メンタルケアに不要なデータは持たない（データ最小化）。
