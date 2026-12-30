# CD Record Leaderboard

Combined Edition の CD Record を閲覧するためのフロントエンドです。記録の一覧と詳細、プレイヤー別の記録、プレイヤーランキングを表示します。画面は Vue 3、Vuetify、TypeScript で構成し、データ取得には CD API を使用します。

## 主な機能

- 記録一覧の表示、ページ切り替え、勝利記録のみの絞り込み
- 記録の詳細表示
- プレイヤー一覧とプレイヤーごとの詳細表示
- プレイヤー一覧の対象年による絞り込み（2025 年から現在の年まで）
- サイクル定義ファイルから `public/cycles.json` を生成

## 必要な環境

- Node.js
- pnpm
- 接続可能な CD API の URL

## セットアップ

依存パッケージをインストールします。

```sh
pnpm install
```

プロジェクトのルートに `.env` ファイルを作成し、CD API の URL を設定します。

```dotenv
VITE_CD_API_URL=https://your-cd-api.example.com
```

`VITE_CD_API_URL` は API のベース URL です。アプリはこの URL の下に `/api` と各 API パスを付けてリクエストします。値に `/api` は含めないでください。

## 開発

開発サーバーを起動します。

```sh
pnpm dev
```

## ビルドとプレビュー

本番用ファイルを `dist` に出力します。

```sh
pnpm build
```

ビルド結果をローカルで確認するには、次を実行します。

```sh
pnpm preview
```

## サイクル定義の更新

`cycle-manager/cycles/` 内の `.txt` ファイルから `SpawnCycleDefs` の値を読み取り、`public/cycles.json` を再生成します。

```sh
pnpm build:cycle
```

## ページ

| パス | 内容 |
| --- | --- |
| `/` | トップページ |
| `/records` | 記録一覧 |
| `/records/:id` | 記録詳細 |
| `/players` | プレイヤー一覧 |
| `/players/:id` | プレイヤー詳細 |
| `/cycles/:name` | サイクルページ |

## 使用技術

- Vue 3
- Vue Router
- Vuetify
- TypeScript
- Vite

