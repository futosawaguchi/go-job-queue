# frontend

go-job-queue のダッシュボード画面です（Next.js + TypeScript + Tailwind CSS）。
Job を一括投入し、Worker が並行処理する様子をリアルタイムに表示します。
システム全体の説明とセットアップ手順は、リポジトリ直下の [README](../README.md) を参照してください。

## 必要なもの

- Node.js 26（`.node-version` で 26.13.1 を指定。nodenv などを使っていれば自動で切り替わります）
- 起動済みのバックエンド（`http://localhost:8080`）

## 起動

```bash
cp .env.local.example .env.local   # 初回のみ
npm install
npm run dev
```

http://localhost:3000 を開きます。

## 環境変数

| 変数 | 内容 | 例 |
|---|---|---|
| `NEXT_PUBLIC_API_URL` | バックエンド（Go の API サーバー）の URL | `http://localhost:8080` |

## 画面の動き

1. 投入数（3・6・9・12 個）を選んで「一括投入する」を押すと、`POST /jobs` を同時に送ります
2. 投入した Job の状態を、0.5 秒ごとに `GET /jobs/:id` で取得して表示します
3. すべての Job が完了か失敗になったら、取得を止めます

画面の実装は `app/page.tsx` にまとまっています。

## コマンド

```bash
npm run dev     # 開発サーバー（:3000）
npm run build   # 本番用ビルド
npm run lint    # ESLint
```
