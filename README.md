# hello-laravel-rust

[Laravel for Rust](https://laravel.com/rust/docs)（Rust で作り直された Laravel。2026年12月時点でベータ版）を触ってみる習作です。
題材は **読書・視聴ログ** アプリ（読んだ本や観た映画を記録するアプリ）です。

AI（Claude Code）に説明してもらいながら、コマンドは自分で打って、一歩ずつ進めています。
環境構築でのつまずきや、途中で考えたことも含めて、経緯はすべて [WORKLOG.md](WORKLOG.md) に残しています。

## いまの状態

- [x] 環境構築（Rust・Laravel CLI）
- [x] `laravel new` で雛形を作成
- [x] 開発環境の DB を SQLite に切り替え
- [x] Welcome ページの表示を確認
- [ ] Welcome ページを書き換える（はじめてのビューの編集）
- [ ] 読書・視聴ログの機能を作る

## フォルダ構成

```
.
├── README.md       … このファイル
├── WORKLOG.md      … 作業の記録（判断の理由やつまずきも含む）
├── brief-hq-*.md   … 最初に受け取った依頼メモ
└── reading-log/    … アプリ本体（Laravel for Rust）
```

## 使っているもの

| 役割 | 使っているもの |
|---|---|
| フレームワーク | Laravel for Rust 0.2（Axum + Tokio） |
| 画面 | Inertia.js + React + TypeScript + Tailwind CSS |
| フロントエンドの道具 | Vite+（`vp`。Vite・テスト・lint・整形をひとまとめにしたもの） |
| DB | SQLite（開発環境） |

## 動かし方

### 必要なもの

- Rust 1.99 以上（[rustup](https://rustup.rs) で入れるのがおすすめ）
- Node.js の LTS 版
- Laravel CLI

  ```sh
  curl -fsSL https://laravel.com/install.sh | sh
  ```

### 手順

```sh
git clone https://github.com/mktoho12/hello-laravel-rust.git
cd hello-laravel-rust/reading-log

npm install
cp .env.example .env
laravel key:generate
```

`.env` の DB の設定を、SQLite 用に書き換えます（`.env.example` は PostgreSQL のままです）。

```ini
DB_CONNECTION=sqlite
DATABASE_URL=sqlite://storage/app/database.sqlite?mode=rwc
```

DB を作って、起動します。

```sh
laravel migrate
laravel dev
```

ブラウザで http://127.0.0.1:8000 を開きます。

- `laravel dev` は、アプリ本体（8000 番）・キューの処理係・Vite（5173 番）の 3 つをまとめて起動します
- 別のマシンで動かして手元のブラウザで見るときは、**8000 番と 5173 番の両方**をポート転送してください。画面の JS や CSS は 5173 番から読み込まれます

## メモ

- Laravel for Rust はベータ版です。1.0 になるまでは、バージョンが上がると書き方が変わることがあります
- インストールした laravel-rust には、そのバージョンに合ったドキュメントが同梱されています。`reading-log/.agents/skills/writing-laravel-rust-apps/scripts/docs-path.sh` を実行すると、その場所がわかります
