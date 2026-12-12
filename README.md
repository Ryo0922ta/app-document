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

- [読書記録アプリの設計](recordBooks/book-record-design.md)
- [読書記録の機能テスト仕様](recordBooks/book-record-test-spec.md)
