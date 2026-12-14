# タスク一覧の絞り込み

[TypeScript 学習アプリの資料目次](index.md)

- [演習資料](sample-task-management/task-list-filtering.md)
- [テスト仕様](sample-task-management/task-list-filtering-test-spec.md)

## テストコード実行

TypeScript版のアプリリポジトリのルートで実行します。Playwright 用の Chromium が未導入の場合は、先にフロントエンドでインストールします。

```bash
(cd sample-task-management/frontend && npx playwright install chromium)
npm --prefix sample-task-management/backend test
npm --prefix sample-task-management/frontend run test:e2e
```

## 読書記録

- [読書記録アプリの設計](recordBooks/読書記録アプリの設計.md)
- [機能テスト仕様の案内](recordBooks/読書記録の機能テスト仕様.md)
  - [バックエンドテスト仕様](recordBooks/読書記録のバックエンドテスト仕様.md)
  - [フロントエンドテスト仕様](recordBooks/読書記録のフロントエンドテスト仕様.md)

### 読書記録のテスト実行

TypeScript 版のアプリリポジトリのルートで実行します。Chromium が未導入の場合は、先にフロントエンドでインストールします。

```bash
(cd recordBooks/frontend && npx playwright install chromium)
npm --prefix recordBooks/backend test
npm --prefix recordBooks/frontend run test:e2e
```

Playwright は専用のメモリ SQLite を使うバックエンドと Vite を起動します。実行前にポート `3001` と `5174` が空いていることを確認します。
