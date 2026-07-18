# 実装プラン（TDD）— 脳内ゴミ箱（Trashing Mind）

本書は TDD（Red → Green → Refactor）で進めるための実装計画。
各ステップは「**先に書く失敗テスト**」を起点に、最小実装で緑にし、リファクタする。

## 確定事項（前提）
| 項目 | 決定 |
|------|------|
| テストDB | **PostgreSQL**（本番同等。SQLiteは使わない） |
| バックのテスト | **Pest** |
| 認証方式 | **Laravel Sanctum の Bearer トークン**（`Authorization: Bearer <token>`） |
| 一般ユーザー登録 | **当面は管理者登録のみ**（公開の自己登録は設けない） |

## 0. テスト戦略

### 0.1 テストピラミッド
```
        E2E (Playwright)         ← 少数。主要ユーザーフローのみ
     統合 (Feature/API, RTL)     ← 中量。APIエンドポイント・画面挙動
   単体 (Pest unit, Vitest)      ← 多数。ドメインロジック・純粋関数
```

### 0.2 ツール
| 層 | 対象 | ツール |
|----|------|--------|
| バック単体/統合 | Laravel API・ドメイン | **Pest**（PHPUnit互換） |
| フロント単体 | ストア・純粋関数・APIクライアント | **Vitest** |
| フロント統合 | Reactコンポーネント | **React Testing Library** |
| E2E | ブラウザ通し | **Playwright** |
| 物理演算 | Matter.js 依存部 | ロジックを分離して単体化（下記 0.4） |

### 0.3 TDD ルール
- 失敗するテストを書くまでプロダクトコードを書かない。
- 1サイクルは小さく。テスト名は仕様を表す日本語で可（例: `it('空文字は具現化できない')`）。
- 各フェーズの「完了条件（DoD）」= 列挙テストが緑 + リファクタ済み + カバレッジ低下なし。

### 0.4 物理演算・描画のテスト方針
Matter.js / Canvas / requestAnimationFrame は直接テストしない。
**ドメインロジックを純粋関数・ストアに分離**し、そこを単体テストする。
- 例: 「オブジェクト上限判定」「破壊でカウンター加算」「displayText 省略」はストア/純粋関数として実装しテスト。
- Matter.js ラッパは薄いアダプタにし、モックで境界を検証（統合は E2E で担保）。

---

## フェーズ構成（依存順）

```mermaid
flowchart TD
    P0[P0 環境構築] --> P1[P1 認証・ロール]
    P1 --> P2[P2 記録保存 API]
    P1 --> P3[P3 管理者 API]
    P0 --> P4[P4 フロント ドメイン/ストア]
    P4 --> P5[P5 物理・破壊 UI]
    P2 --> P6[P6 フロント統合(一般)]
    P4 --> P6
    P3 --> P7[P7 フロント統合(管理者)]
    P6 --> P8[P8 E2E]
    P7 --> P8
```

---

## P0. 環境構築（テスト基盤を先に緑化）

TDDに入る前に「テストが動く」状態を作る。ここはセットアップ。

- [ ] Docker Compose（`frontend` / `api` / `db=PostgreSQL 16`）雛形
- [ ] Laravel 11 + Sanctum 導入、`.env.example`、テスト用DB（**専用のPostgreSQL**。`.env.testing`）
- [ ] Pest 導入。`php artisan test` が空スイートで緑
- [ ] Vite + React + TS、Vitest + RTL 導入。`npm test` が空スイートで緑
- [ ] Playwright 導入。スモーク（トップが開く）1本
- **DoD**: CI/ローカルで3種のテストランナーが起動し、サンプルが緑。

---

## P1. 認証・ロール（バック）

### TDDサイクル
1. **Red**: `POST /api/auth/login` 系の Feature テスト
   - `正しい資格情報でBearerトークンを取得できる`
   - `誤ったパスワードは401`
   - `is_active=false のユーザーはログイン不可`
   - `発行トークンで GET /me が通り、ロールを含めて返す`
   - `トークン無し/不正で /me は401`
   - `logout でトークンが失効する`
2. **Green**: User に `role`/`is_active` マイグレーション、Login/Logout/Me コントローラ、Sanctum（`createToken` で Bearer 発行）
3. **Refactor**: FormRequest 抽出、レスポンス整形の共通化

> 認証は Bearer トークン方式。フロントは取得トークンを保持し `Authorization: Bearer` で送る。
> 一般ユーザーの登録エンドポイントは設けない（作成は P3 の `POST /admin/users` のみ）。

### ロール認可
- **Red**: `role:admin` ミドルウェアのテスト
  - `user は /admin/* にアクセスすると403`
  - `admin は /admin/* にアクセスできる`
- **Green**: `EnsureRole` ミドルウェア / Gate
- **DoD**: 認証・ロール分岐テストが緑。管理者は Seeder で作成しテストで利用。

---

## P2. 記録保存 API（バック・一般ユーザー）

### TDDサイクル: `POST /api/trash-entries`
- **Red**（Feature）
  - `認証userは記録を保存でき201とidを返す`
  - `content空はバリデーションエラー422`
  - `content141字以上は422`
  - `emotionは存在するタグのみ許可(不正は422)`
  - `intensityは1..5のみ`
  - `保存された本文は暗号化されDB生値と平文が一致しない`
  - `記録は必ずログインユーザーに紐付く`
  - `未認証は401`
- **Green**: マイグレーション（trash_entries）、TrashEntry モデル（`encrypted` cast, SoftDeletes）、StoreTrashEntryRequest、Controller、EmotionTag マスタ Seeder
- **Refactor**: 保存ロジックを Service へ

### `PATCH /api/trash-entries/{id}`（破壊方法の付随更新）
- **Red**: `本人の記録のdestroyed_byを更新できる` / `他人の記録は404/403`
- **Green**: Policy（本人のみ）
- **DoD**: 上記テスト緑。EmotionTag Seeder 完備。

---

## P3. 管理者 API（バック）

### ユーザー管理
- **Red**（Feature, admin認証）
  - `GET /admin/users 一覧を返す(ページング)`
  - `検索クエリで絞り込める`
  - `POST /admin/users でuserを作成`
  - `PATCH /admin/users/{id} でrole変更・有効/停止`
  - `user ロールは全て403`
- **Green**: Admin\UserController、リクエスト、Policy/Gate

### テキスト参照（メンタルケア）
- **Red**
  - `GET /admin/trash-entries は全ユーザー分を返す`
  - `ユーザー/期間/感情でフィルタできる`
  - `本文が復号されて返る`
  - `GET /admin/trash-entries/{id} 詳細`
  - `user ロールは403`
- **Green**: Admin\TrashEntryController、フィルタ（クエリスコープ）
- **Refactor**: フィルタを Query オブジェクト/スコープへ
- **DoD**: 管理者APIテスト緑。（監査ログは拡張として別チケット）

---

## P4. フロント ドメイン/ストア（Vitest）

物理・描画に依存しない純粋ロジックを先に固める。

### 純粋関数
- **Red**（Vitest）
  - `makeDisplayText: 20字超は先頭20字+…`
  - `makeDisplayText: 空/空白のみは生成不可を示す`
  - `canSpawn: objects.length >= maxObjects で false`
- **Green**: `src/domain/*.ts`

### ストア（Zustand）
- **Red**
  - `spawn(text) で objects が1件増え state=falling`
  - `上限到達時 spawn は無視される`
  - `destroy(id) で該当が消え total_destroyed +1`
  - `explodeAll() で objects が空になる`
  - `全破壊で mode=cleared, showPraise=true`
  - `resetSession() で input に戻る`
- **Green**: `src/store/trashStore.ts`（副作用=Matter呼び出しは注入で差し替え可能に）
- **Refactor**: Matter アダプタを interface 化しモック注入

### APIクライアント
- **Red**（Vitest + MSW でモック）
  - `saveEntry は POST /trash-entries を叩き id を返す`
  - `401時に認証エラーを伝播`
- **Green**: `src/api/client.ts`
- **DoD**: ドメイン/ストア/クライアントのテスト緑。UI・物理なしで論理が完結。

---

## P5. 物理・破壊 UI（薄く、境界のみ）

- **Red**: Matter アダプタのモックで
  - `spawn 時アダプタ.addBody が呼ばれる`
  - `destroy 時アダプタ.removeBody が呼ばれる`
  - `ゴミ箱センサー衝突コールバックで store.destroy が呼ばれる`
- **Green**: `src/physics/matterAdapter.ts`（実 Matter.js）＋結線
- 描画（Canvas/パーティクル/アニメ）は単体テスト対象外。手動確認＋E2Eのスモークで担保。
- **DoD**: 結線テスト緑。実機で落下・D&D・爆破が目視で動く。

---

## P6. フロント統合・一般ユーザー画面（RTL）

- **Red**（RTL, API=MSWモック）
  - `入力が空だと「ぶちまける」無効`
  - `ぶちまけるでsaveEntryが呼ばれ入力欄がクリアされる`
  - `初回は利用目的の通知(S-02)が表示される`
  - `全破壊後に「お疲れ様！」が表示される`
  - `設定でエフェクト強度を変更できる`
- **Green**: InputPanel / Controls / NoticeDialog / Settings / MainScreen
- **DoD**: 一般ユーザー画面の統合テスト緑。

---

## P7. フロント統合・管理者画面（RTL）

- **Red**
  - `ユーザー一覧が表示・検索できる`
  - `ユーザーの有効/停止を切り替えられる`
  - `テキスト参照でフィルタ結果が表示される`
  - `詳細で本文・感情・破壊方法が表示される`
  - `userロールでは管理画面に到達できない(ガード)`
- **Green**: admin/UserManagement / EntryList / EntryDetail、ルートガード
- **DoD**: 管理者画面の統合テスト緑。

---

## P8. E2E（Playwright）

主要フローのみ（多くしない）。
- **Red/シナリオ**
  - `一般: ログイン→書く→ぶちまける→ゴミ箱で破壊→お疲れ様表示`
  - `一般: 爆破で全消去`
  - `管理者: ログイン→テキスト参照で該当ユーザーの投稿が見える`
  - `認可: userが/adminへ行くと弾かれる`
- **DoD**: 上記E2Eが緑。CIに組み込み。

---

## 進め方・運用
- ブランチはフェーズ単位（例 `feat/p1-auth`）。各サイクルで小さくコミット（Red→Green→Refactorが分かる粒度）。
- コミット前に該当ランナー（`php artisan test` / `npm test`）を必ず緑に。
- カバレッジは「重要ロジック（ストア・ドメイン・API認可）」を厚く。描画は追わない。
- 設計変更が出たら `docs/` と `CLAUDE.md` を更新して整合を維持。

## テストコマンド（P0で確定）
- バック：`php artisan test` / `./vendor/bin/pest`
- フロント単体：`npm test`（Vitest）
- E2E：`npx playwright test`

## 判断済み（→「確定事項」参照）
- テストDB＝PostgreSQL / テスト＝Pest / 認証＝Bearerトークン / 登録＝管理者のみ。
- 本プランは確定。次アクションは **P0（環境構築）** から着手。
