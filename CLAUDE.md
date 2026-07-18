# CLAUDE.md — 脳内ゴミ箱（Trashing Mind）

このファイルはプロジェクトの共有コンテキスト。詳細設計は `docs/` を参照する。

## プロダクト概要
「モヤモヤを書いて、物理的にぶっ壊してスッキリする」超短期ストレス解消アプリ。
一般ユーザーはテキストを書き出し → 紙くず／岩に具現化 → ゴミ箱D&D or 爆破で粉砕して消す。
書かれた内容はDBに保存され、**管理者がメンタルケアの観点で参照**する。

- 位置づけ：個人ポートフォリオ作品（フロントのアニメーション／物理演算 ＋ Laravel の API/DB/認可 をアピール）。

## 技術スタック（確定）
- **フロント**：React 18 + TypeScript + Vite / 物理演算 **Matter.js** / Canvas + CSS Animations / 状態管理 Zustand / 通信 Axios
- **バック**：**Laravel 11**（PHP 8.3）+ **Laravel Sanctum**（SPA認証）/ Eloquent
- **DB**：**PostgreSQL 16**
- **インフラ**：Docker Compose（`frontend` / `api` / `db`、拡張で `redis`）/ Nginx + PHP-FPM
- **拡張（任意）**：効果音（Web Audio）、ねぎらい音声（SpeechSynthesis）、AI分析（`Ai` ディレクトリ想定）

## ロール（重要）
| ロール | できること |
|--------|-----------|
| `admin` | 一般ユーザー管理（一覧・登録・編集・有効/停止）、入力テキストの参照 |
| `user` | ログイン＋フロント操作（入力・破壊）のみ。**自分の入力テキストは参照しない**（捨てているため履歴画面なし） |

## 主要な設計判断（背景）
- 入力テキストは**保存する**（超短期の「残さない」案から変更）。用途は管理者によるメンタルケア。
- 保存はサービスの前提（保存ON/OFFトグルは持たない）。ただし一般ユーザーへ**利用目的を初回に明示**（透明性）。
- 一般ユーザー向けの振り返り／履歴画面は**設けない**。
- 本文 `content` は**暗号化**して保管。参照は `admin` のみ（`role:admin` ＋ Gate/Policy）。

## データモデル（要点）
- `users`：`role`(admin|user)、`is_active` を持つ。管理者は Seeder で初期投入。
- `trash_entries`（中核）：`user_id`, `content`(暗号化), `emotion`(FK), `intensity`(smallint 1..5), `shape`(paper|rock), `destroyed_by`(trashcan|explode)。SoftDeletes。
- `emotion_tags`：感情マスタ（anxiety/anger/sadness/apathy/other）。
- `user_settings`：`ask_emotion`, `sound_enabled`, `voice_enabled`, `effect_level`, `total_destroyed`。
- PostgreSQL 注意：`tinyint` は使わず `smallint`。Laravel の `enum()` は varchar+CHECK になる。

## API（概要・`/api`、Sanctum Bearer トークン）
- 認証は **Bearer トークン**（`createToken` 発行、`Authorization: Bearer <token>`）。
- 一般ユーザーの**自己登録は無し**（アカウントは管理者が `POST /admin/users` で作成）。
- 共通：`POST /auth/login`, `POST /auth/logout`, `GET /me`
- user：`POST /trash-entries`, `PATCH /trash-entries/{id}`, `GET|PATCH /settings`
- admin：`GET|POST /admin/users`, `PATCH /admin/users/{id}`, `GET /admin/trash-entries`, `GET /admin/trash-entries/{id}`, `GET /admin/stats/summary`
- 一般ユーザーに「自分の記録を取得・削除するAPI」は提供しない。

## ドキュメント（docs/）
- `docs/require.md` … 要件定義（ロール別スコープ・機能/非機能要件）
- `docs/architecture.md` … アーキテクチャ（Mermaid: 全体像・Docker構成・シーケンス）
- `docs/model.md` … モデル（Mermaid: ER図・状態遷移、Eloquent定義）
- `docs/disp.md` … 画面設計（ログイン→ロール分岐、一般/管理者の各画面）
- `docs/plan.md` … 実装プラン（TDD・フェーズ構成・テスト戦略）

## 規約・作業方針
- **TDD で実装する**（Red→Green→Refactor）。バック=Pest、フロント=Vitest+RTL、E2E=Playwright。テストDBは本番同等の PostgreSQL。詳細は `docs/plan.md`。
- 物理演算/描画（Matter.js/Canvas）は単体テストせず、ドメインロジックを分離してテストする。
- ドキュメントは全て `docs/` に置く。図は可能な範囲で **Mermaid** を使う（ツリー構成図は通常のコードブロック）。
- センシティブ情報（メンタルヘルス）を扱う。参照制限・透明性・暗号化・監査ログ（拡張）を常に意識する。
- 破壊はあくまで**画面上の演出**。DBの記録は消さない。
- 設計変更が生じたら、4ドキュメントと本ファイルの整合を保つ。
