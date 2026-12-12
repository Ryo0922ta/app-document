---
type: Exercise
title: タスク一覧の絞り込みの演習
description: タスク一覧を状態で絞り込む機能の合格条件と実装手順。
---

# タスク管理の演習 — 一覧の絞り込み

TypeScript の Hono API と React + Vite の画面をつなぎ、完了・未完了でタスク一覧を絞り込む。選択した条件が React から HTTP のクエリを通り、Hono の一覧取得処理に届くまでを説明できることが目標。

## 現在地

対象は `learning-app` の `feature/learning-app-typescript` ブランチ。

- `sample-task-management/frontend/src/App.tsx` はサンプル3件を表示し、「すべて」「完了」「未完了」の選択を `selectedStatus` に保持する。前回は型チェック、本番ビルド、Chrome でのサンプル表示と選択切り替えを確認済み。
- `sample-task-management/frontend/vite.config.ts` は開発時に `/tasks` を `http://localhost:3000` に転送する。
- `sample-task-management/backend/package.json` に Hono の依存関係と起動コマンドがある。Hono の起動処理、一覧 API、今回の自動テストはこれから用意する。

## API の合格条件

成功時は `200 OK` とタスクの JSON 配列を返す。各タスクは現在の画面で使っている `id`（数値）、`title`（文字列）、`completed`（真偽値）を持つ。下表の ID は、現在の画面のサンプル3件を API のデータにした場合の期待値。

| リクエスト | HTTP ステータス | 期待結果 |
| --- | --- | --- |
| `GET /tasks` | `200` | 全件。ID 1、2、3 |
| `GET /tasks?status=completed` | `200` | 完了済み。ID 1 |
| `GET /tasks?status=pending` | `200` | 未完了。ID 2、3 |
| `GET /tasks?status=unknown` | `400` | 不正な条件として拒否する |

## 画面の合格条件

1. 初期表示の「すべて」で `GET /tasks` が送られ、3件が表示される。
2. 「未完了」を選ぶと `?status=pending` が送られ、未完了の2件が表示される。
3. 「完了」を選ぶと `?status=completed` が送られ、完了済みの1件が表示される。
4. 「すべて」に戻すとクエリなしでリクエストされ、3件が再表示される。

## 分担

| 担当 | 作業 |
| --- | --- |
| 学習者 | Hono の `GET /tasks` ハンドラーで `status` を受け取り、一覧取得処理へ渡す。有効でない値には `400` を返す |
| 学習者 | `sample-task-management/frontend/src/App.tsx` の `App` で、`selectedStatus` に応じてリクエスト先を決め、API から取得した一覧を表示する |
| Codex | 作成済みの Vite 設定と一覧画面の土台を教材として使い、学習者の実装にはヒントと答え合わせで伴走する |

## 確認方法

- **手動確認**。学習者は実装前に各リクエストで返る ID を予想する。実装後はブラウザの開発者ツールの Network で、ボタンを押したときの URL と応答を画面表示と照合する。
- **自動確認の計画**。Vitest の API テストで上表の4ケースについて HTTP ステータスと成功時の ID を確認する。Playwright では初期表示の後に「未完了」「完了」「すべて」の順に押し、表示されるタスクを確認する。テストを書く担当と追加ファイルはテスト実装前に合意する。

## 実装の流れ

### ① ボタンごとに、HTTP リクエストと返るタスクの ID を書く

上の「API の合格条件」と、`sample-task-management/frontend/src/App.tsx` の `sampleTasks` を見て、次の表を埋めてください。HTTP リクエスト欄にはメソッドとパスを書き、絞り込み条件がある場合はクエリも付けてください。

| 選ぶボタン | 一覧 API への HTTP リクエスト          | レスポンスに含まれるタスクの ID |
| ----- | ----------------------------- | ----------------- |
| すべて   | `GET /tasks?status=all`       | 1,2,3             |
| 完了    | `GET /tasks?status=completed` | 1                 |
| 未完了   | ``GET /tasks?status=pending`` | 2,3               |
|       |                               |                   |

### ② Hono を起動し、全件取得を確認する

Hono をポート `3000` で起動し、`GET /tasks` でサンプル3件を JSON として返す。レスポンスのステータスが `200` で、ID 1、2、3 が含まれることを確認する。

### ③ Hono で絞り込み条件を渡す

`GET /tasks` のハンドラーで `status` を受け取り、一覧取得処理に渡す。完了と未完了で返る ID を①の予想と照合し、不正な値では `400` が返ることを確認する。

### ④ React から API につなぐ

`selectedStatus` に応じてリクエスト先を組み立て、初期表示と選択の切り替え時に API から取得したタスクを一覧に表示する。

### ⑤ 画面とテストで確かめる

「未完了」「完了」「すべて」の順に押し、ブラウザの開発者ツールの Network に出る URL と画面上のタスクを照合する。API の4ケースは Vitest、画面の切り替えは Playwright で確認する。
