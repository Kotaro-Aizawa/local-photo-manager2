# ローカル画像ビューワー

このプロジェクトは、Next.jsを使用したローカルな画像管理アプリケーションです。
手を動かす練習として、実装してみます。

## 概要

このアプリケーションは以下の機能を提供します：
- 画像を大きく表示する機能
- 表示候補の画像を表示する機能
- 画像をタグで検索する機能
- タグを管理する機能

## 技術スタック

- [Next.js](https://nextjs.org) - Reactフレームワーク
- [PostgreSQL](https://www.postgresql.org/) - データベース (v17)
- [Node.js](https://nodejs.org/) - ランタイム環境 (npm v10.9.2)

## 開発環境のセットアップ

1. リポジトリをクローンします：
```bash
git clone [リポジトリURL]
cd [プロジェクト名]
```

2. 依存関係をインストールします：
```bash
npm install
```

3. 環境変数を設定します：
```bash
cp .env.example .env
```
`.env`ファイルを開き、必要な設定値を更新してください。

4. データベースをセットアップします：
```bash
# PostgreSQLサービスが起動していることを確認してください
npm run db:setup  # マイグレーションとシードの実行
```

5. 開発サーバーを起動します：
```bash
npm run dev
```

[http://localhost:3000](http://localhost:3000)をブラウザで開いて確認できます。

## 使用方法

1. 画像の表示
   - メイン画面で画像を選択すると大きく表示されます
   - サイドバーには表示候補の画像一覧が表示されます

2. タグ管理
   - 画像にタグを追加・削除できます
   - タグによる検索が可能です

## 開発について

このプロジェクトは学習目的で作成されています。プルリクエストや提案は歓迎します。

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

## データベースのマイグレーション

このプロジェクトでは `node-pg-migrate` を使用してデータベースのマイグレーションを管理しています。

### マイグレーションの実行

1. データベースの接続情報を設定：
```bash
export DATABASE_URL="postgres://postgres:5432110@localhost:5432/local_photo_manager"
```

2. マイグレーションの実行：
```bash
npx node-pg-migrate up
```

3. マイグレーションのロールバック：
```bash
npx node-pg-migrate down
```

### 新しいマイグレーションの作成

1. 新しいマイグレーションファイルの作成：
```bash
npx node-pg-migrate create my-migration-name
```

2. 作成されたマイグレーションファイル（`migrations/XXXXXXXXXXXXXX_my-migration-name.js`）を編集します。

3. マイグレーションファイルの基本構造：
```javascript
exports.up = (pgm) => {
  // マイグレーション実行時の処理
  pgm.sql(`
    CREATE TABLE example (
      id SERIAL PRIMARY KEY,
      name TEXT NOT NULL
    );
  `);
};

exports.down = (pgm) => {
  // ロールバック時の処理
  pgm.sql(`
    DROP TABLE IF EXISTS example;
  `);
};
```

### 注意事項

- マイグレーションを実行する前に、PostgreSQLサーバーが起動していることを確認してください
- 本番環境でのロールバックは慎重に行ってください
- マイグレーションファイルをコミットする前に、`up`と`down`の両方の処理が正しく動作することを確認してください
