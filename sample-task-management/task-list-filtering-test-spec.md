---
type: Test Specification
title: タスク一覧の絞り込みのテスト仕様
description: タスク一覧の絞り込みを確認する API テストと画面テストの仕様。
---

# テスト仕様書 — タスク一覧の絞り込み（TypeScript）

## 対象と分担

対象は `learning-app` の `feature/learning-app-typescript` ブランチ。Hono の `GET /tasks` と React のタスク一覧を確認する。全件取得には `status=all` を使い、`status` の省略は `400` とする。関連資料は [タスク一覧の絞り込みの演習](task-list-filtering.md)。

| 担当 | 作業 | 対象ファイル（アプリのルートから） |
| --- | --- | --- |
| Codex（作成・実行済み） | 「未完了」の API テストと画面テストを1件ずつ用意 | `sample-task-management/backend/src/routes/tasks.test.ts`、`sample-task-management/frontend/e2e/task-filter.spec.ts` |
| 澤内 | 下記の API テスト4件と画面テスト1件を既存のサンプルと同じファイルに追加 | `sample-task-management/backend/src/routes/tasks.test.ts`、`sample-task-management/frontend/e2e/task-filter.spec.ts` |

## テストデータ

| ID  | タスク名               | 完了状態 |
| --- | ------------------ | ---- |
| 1   | タスク一覧の表示項目を決める     | 完了   |
| 2   | 一覧 API のレスポンスを確認する | 未完了  |
| 3   | 完了・未完了の条件を API に渡す | 未完了  |

## API テスト（Vitest）

既存サンプルと同様に `tasksRoute.request()` で Hono のルートを直接呼び出す。各行を独立したテストにする。すべてのケースで HTTP ステータスを確認し、成功ケースでは JSON 配列から ID を取り出して期待値と照合する。

| ケース            | 入力                            | 合格条件                               |
| -------------- | ----------------------------- | ---------------------------------- |
| API-01 全件取得    | `GET /tasks?status=all`       | HTTP `200`。返るタスクの ID は `[1, 2, 3]` |
| API-02 未完了のみ取得 | `GET /tasks?status=pending`   | HTTP `200`。返るタスクの ID は `[2,3]`     |
| API-03 完了のみ取得  | `GET /tasks?status=completed` | HTTP `200`。返るタスクの ID は `[1]`       |
| API-04 不正な条件   | `GET /tasks?status=unknown`   | HTTP `400`                         |
| API-05 条件の省略   | `GET /tasks`                  | HTTP `400`                         |

## 画面テスト（Playwright）

**画面-01 「完了」を選び、「すべて」に戻す**

各手順の表示を確認してから次の操作に進む。リクエストではパス `/tasks` とクエリ `status` の値を確認する。一覧件数とタスク名を照合し、期待するタスクが表示されていることを確認する。

| 手順 | 操作 | リクエスト | 画面の合格条件 |
| --- | --- | --- | --- |
| 1 | タスク一覧のトップページを開く | `GET /tasks?status=all` | 「すべて」が選択され、ID 1・2・3 に対応する3件のタスク名が表示される |
| 2 | 「完了」を押す | `GET /tasks?status=completed` | 「完了」が選択され、「タスク一覧の表示項目を決める」だけが表示される |
| 3 | 「すべて」を押す | `GET /tasks?status=all` | 「すべて」が選択され、ID 1・2・3 に対応する3件のタスク名が再表示される |

リクエストを待つ処理は、ページを開く前やボタンを押す前に準備する。画面の表示確認には、期待した件数やテキストが出るまで待つ Playwright のアサーションを使う。

## 実行方法と完了条件

アプリリポジトリのルートから実行する。Playwright 用の Chromium が未導入の場合は先に `(cd sample-task-management/frontend && npx playwright install chromium)` を実行する。

```bash
npm --prefix sample-task-management/backend test
npm --prefix sample-task-management/frontend run test:e2e
```

追加した5件と既存サンプル2件がすべて通過したら完了。実行結果は API テスト5件、画面テスト2件になる。
