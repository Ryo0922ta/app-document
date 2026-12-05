# Java × TypeScript 並行学習ロードマップ

## 1. 学習の背景

Javaの実務経験を生かしながら、TypeScriptによるバックエンド開発にも取り組む。
AIを活用する時代において、特定の言語の書き方だけでなく、仕様・設計・コード・AIの出力を読み解き、実装の妥当性を判断できる能力を身につける。

## 2. 学習目標

- Java / Spring Bootで得た実務知識を深める。
- TypeScript / Honoで同様のバックエンド処理を実現できるようになる。
- 言語固有の仕組みと、言語に依存しない設計原則を区別する。
- 仕様書、公式ドキュメント、ソースコード、AI生成コードを読み解く力を高める。
- DB設計、テスト、クラウドへのデプロイまで一通り経験する。
- AIへの依存度を段階的に下げ、自分で設計・実装・検証できる範囲を広げる。

## 3. 採用する技術スタック

| 分類 | Java版 | TypeScript版 |
|---|---|---|
| 言語 | Java | TypeScript |
| バックエンド | Spring Boot | Hono |
| 実行環境 | JVM | Node.js（ローカル）、Cloudflare Workers（公開時） |
| フロントエンド | React + Vite（共通利用可能） | React + Vite |
| ローカルDB | MySQL | PostgreSQL |
| DBアクセス | MyBatis | 生SQL / Drizzle |
| バリデーション | Bean Validation | Zod |
| テスト | JUnit | Vitest |
| E2Eテスト | Playwright | Playwright |
| ローカル環境 | Docker | Docker |
| 公開先 | 今回は対象外 | Cloudflare Workers + D1（第一候補） |

Java版の技術は既存の実務経験を基準とする。TypeScript版では、まずNode.js環境で基礎を学び、後からWorkersへの移行を検証する。

## 4. 学習方法

### 4.1 同じ題材を異なる言語で実装する

共通の仕様・業務ルール・期待結果・テスト観点を用意し、Java版とTypeScript版を実装する。
内部構造まで無理に一致させず、それぞれの言語やフレームワークに適した実装も比較する。

```mermaid
flowchart TD
    A[共通の要件・仕様] --> B[Java / Spring Boot]
    A --> C[TypeScript / Hono]
    B --> D[共通の合格条件で検証]
    C --> D
    D --> E[共通点・相違点を比較]
    E --> F[学習内容を記録]
```

### 4.2 自分で実装する割合を段階的に増やす

| 段階 | 学習者 | AI | 目的 |
|---|---:|---:|---|
| 準備 | 主に読解・動作確認 | 主に実装 | 全体像の理解 |
| 第1段階 | 20% | 80% | 小さな処理の自力実装 |
| 第2段階 | 40% | 60% | 複数の処理を組み合わせる |
| 第3段階 | 60% | 40% | 業務処理・設計・テストの自力実装 |
| 復習 | 60% | 40% | 別の業務仕様で知識を応用する |

割合はコード行数ではなく、事前に決めた実装課題・責務・難易度を基準とする。厳密な工数比率ではなく学習上の目安とする。

Java版とTypeScript版の習熟度は別々に管理し、一方が先に進んでも問題ない。

### 4.3 柔軟に言語を切り替える

- Java版を実装した後、同じ機能のTypeScript版を読む。
- TypeScript版を先に実装し、Java版で答え合わせすることも可能とする。
- 同じ言語に飽きた場合は、もう一方の言語に切り替える。
- 両言語を毎日学ぶことや、同時に完成させることは必須にしない。
- 比較が必要な機能については、後から同じ合格条件で検証する。

## 5. 学習用アプリ一覧

以前のJava学習計画で選定した5課題を両言語で共通利用する。

| 順序 | アプリ・課題 | 学習者担当 | 主な学習内容 |
|---|---|---:|---|
| 0 | タスク管理 | 準備 | CRUD、処理の流れ、コード読解 |
| 1 | 読書記録 | 20% | INSERT、入力チェック、テスト |
| 2 | 備品貸出 | 40% | JOIN、貸出・返却ルール、状態管理 |
| 3 | 在庫管理 | 60% | トランザクション、排他制御、検索、業務ルール |
| 4 | 注文キャンセル | 60%（復習） | 状態遷移、在庫戻し、ロールバック、異常系 |

※ アプリの詳細仕様・担当範囲は、各課題開始時にメンターと決定する。上記の学習内容には今回の提案も含む。

### 5.1 JavaとTypeScriptの比較観点

| Java / Spring Boot | TypeScript / Hono | 比較する内容 |
|---|---|---|
| Controller | Route / Handler | HTTPリクエストの受付 |
| Service | Service / 関数 | 業務ロジックの責務 |
| MyBatis Mapper | Repository / 生SQL / Drizzle | DBアクセス |
| DTO | type / interface / Zod | データ構造と実行時検証 |
| DI / Bean | コンストラクタ注入など | 依存関係の管理 |
| Spring Security | Middlewareなど | 認証・認可 |
| @Transactional | DBドライバー等のトランザクションAPI | 原子性・ロールバック |
| ExceptionHandler | onErrorなど | 例外処理 |
| JUnit | Vitest | 自動テスト |

対応関係は責務・目的による比較であり、完全に同等の機能という意味ではない。

### 5.2 TypeScriptの追加学習シリーズ：Markdown → ER図作成ツール

既存の5課題は削除せず、TypeScript・React・Playwrightを楽しみながら学べる別系列として追加する。Javaの20%・40%・60%の進捗とは独立して進め、自由に切り替える。Java版の実装は任意とする。

共通構成：TypeScript / Hono / Node.js / React / Vite / Vitest / Playwright。PostgreSQLは保存機能などが必要になったときに追加する。変換・描画だけならDBは不要。

| 段階 | 成果物 | Playwrightの学習テーマ |
|---|---|---|
| 第1弾 | Markdown → Mermaid構文テキスト | 入力と文字列の検証 |
| 第2弾 | Mermaid構文 → ER図（SVG） | DOM・非同期描画・異常系 |
| 最終弾 | Markdown → ER図の統合ツール | 一気通貫の操作・設定変更・回帰テスト |

#### 第1弾：Markdown → Mermaid構文

- React + ViteでMarkdown入力欄とMermaid構文出力欄を作る。
- Honoの変換APIに入力を送信し、TypeScriptの純粋な変換関数で処理する。
- 受け付けるMarkdownの表形式、型、主キー、外部キーの表現を先に仕様化する。
- Playwright：`fill()`、`toHaveText()`で期待する構文を確認する。空入力、不正形式、再入力も検証する。厳密な空白・改行が仕様なら `textContent()` の完全一致も使う。
- Vitest：変換関数の正常系・境界値・不正入力を検証する。期待値は実装結果から逆算せず、仕様から決定する。

#### 第2弾：Mermaid構文 → ER図

- MermaidライブラリをReact側で利用し、ER図をSVGとして描画する。
- Playwright：正しい構文でSVGが表示され、期待するエンティティ名・関連が存在し、エラーが表示されないことを確認する。
- 不正構文ではエラーを表示し、修正後に復旧すること、古い図が誤って残らないことを検証する。
- `toBeVisible()`、自動リトライ、非同期処理の待機を学ぶ。固定時間のsleepに依存しない。

#### 最終弾：Markdown → ER図統合ツール

- 第1弾と第2弾を統合し、Markdown入力から変換・描画まで実行できるようにする。
- 設定ボタン、モーダル、自動関連推論の有効・無効を追加する。推論規則は事前に仕様化する。
- Playwright：入力からSVG表示まで一気通貫で検証する。設定ボタンのクリック、モーダル表示、チェックボックス変更、推論による関連線の増減を確認する。明示された関連は維持されることも検証する。
- 保存・履歴機能は任意。追加する場合はPostgreSQL / Docker / 生SQLまたはDrizzleを使い、DB設計・API・永続化を学ぶ。
- 最終的にCloudflare Workersへ公開する。DBを追加した場合はD1への移行または外部PostgreSQL + Hyperdriveを検討する。DB不要ならWorkersと静的アセットのみで構成する。

```mermaid
flowchart LR
    A[React / Vite: Markdown入力] --> B[Hono: 変換API]
    B --> C[Mermaid構文]
    C --> D[React / Mermaid: SVG描画]
    B -. 保存機能を追加する場合 .-> E[PostgreSQL]
```

### 5.3 機能実装とテストを同時に育てる共通ルール

1. 機能の仕様・期待結果・正常系と異常系を決める。
2. AIと学習者の実装担当およびテスト担当を決める。
3. 機能と対応するテストを実装する（テスト先行でも並行でもよい）。
4. 新規テストと既存の回帰テストを実行する。
5. 期待値・アサーションをレビューし、仕様と不一致なら修正する。
6. コードとテストの意味を説明し、学習記録を更新する。

Playwrightは画面がある機能で最初から使う。純粋関数の詳細はVitest、APIの詳細はAPIテスト、Java版の内部処理はJUnitで補完し、すべての組み合わせをE2Eに集中させない。画面操作では可能な限り `getByRole()` や `getByLabel()` を利用し、生成SVGの内部構造への過度な依存を避ける。

## 6. 技術学習ロードマップ（Phase 1〜5）

アプリ別の学習段階（準備・20%・40%・60%）と、技術の習得段階（Phase 1〜5）は別軸とする。すべての技術を習得してからアプリを作るのではなく、必要になった技術を順次追加する。

### Phase 1：TypeScriptのバックエンド基礎と最小限の画面・テスト

**技術：TypeScript / Hono / Node.js / React / Vite / Vitest / Playwright**

- TypeScriptの型、関数、クラス、非同期処理（async / await）
- HTTP、REST API、ルーティング、リクエスト・レスポンス
- Middleware、例外処理、Zodによる入力検証
- Java版とTypeScript版の処理フロー比較

- React + Viteで最小限の入力・出力画面を用意し、初回からPlaywrightで検証する。
- 変換ロジックはVitest、APIはHonoのテスト、画面操作はPlaywrightで検証する。

完了条件：小規模なAPIと画面を動かし、処理の流れを説明でき、正常系・異常系のテストが通る。

### Phase 2：実務に近いバックエンド設計

**技術：PostgreSQL / Docker / 生SQL / Drizzle**

- Controller・Service・Repositoryの責務分離
- 依存関係の管理とDI
- DB設計、CRUD、JOIN、インデックス、実行計画
- トランザクション、排他制御、ロールバック
- MyBatisとのSQL記述方法の比較
- 認証・認可の基礎
- 必要に応じて大量データ投入をローカルで検証する

完了条件：業務ルールを持つAPIをDBと連携させ、異常系での挙動を説明できる。

### Phase 3：フロントエンドとの連携

**技術：React / Vite**

- コンポーネント、フォーム、状態管理
- API連携、ローディング、エラー表示
- フロントエンドとバックエンドの責務分離
- 共通API仕様に従ってJava版・TypeScript版を切り替えて接続する

- Phase 1で導入した画面を拡張し、MermaidのSVG描画・設定操作なども学ぶ。
- 機能追加ごとにPlaywrightの回帰テストを増やす。

完了条件：画面からAPIを呼び出して目的の処理を実行でき、画面操作のテストが通る。

### Phase 4：テストの体系化と品質向上

**技術：JUnit / Vitest / Playwright**

- ユニットテスト、結合テスト、E2Eテスト
- 正常系、異常系、境界値、業務ルールの検証
- カバレッジの計測と不足するテスト観点の確認
- AI生成テストの期待値やアサーションの妥当性をレビューする
- 同一仕様について両言語で同じ合格条件を使用する

完了条件：正常系だけでなく重要な異常系も検証し、なぜそのテストで仕様を確認できるか説明できる。

※ PlaywrightはPhase 1から導入し、機能ごとにテストを追加する。Phase 4は初回導入ではなく、既存テストの改善・体系化を行う。

### Phase 5：クラウドへのデプロイ

**技術：Cloudflare Workers / D1 / Wrangler**

- HonoをNode.jsからWorkersへ移行する際の違いを確認する
- React + Viteのビルドと静的アセットの配信
- 環境変数、シークレット、DBバインディング、ログ管理
- D1のSQL方言・マイグレーション・トランザクション制約を確認する
- PostgreSQLのSQLやデータアクセスを必要に応じて変更する
- 必要なDB機能がD1で実現できなければ、外部PostgreSQL + Hyperdriveを検討する
- 公開環境での動作確認、認証・認可、料金・利用上限の確認
- 公開URLに対するPlaywrightのスモークテスト（公開環境に破壊的なデータ操作を行わない）

完了条件：練習用アプリを公開し、ローカル環境との違いとデプロイ手順を説明できる。

※ 全アプリを公開する必要はない。代表的なアプリ1つを選ぶ。Markdown → ER図ツールも公開候補とする。
※ Voidや別のフレームワークの比較は今回の必須範囲に含めない。

## 7. メンターエージェントとの連携

以前検討した `learning-mentor` と学習記録スキルを活用する。

1. 学習するアプリ・言語・課題を選択する。
2. メンターが仕様、期待結果、合格条件、AI担当・学習者担当を提示する。
3. 学習者が担当範囲を確認・承認する。
4. AIはAI担当部分のみ実装する。
5. 学習者はコードを読み、自分の担当部分を実装する。
6. 質問時は原則としてヒントを提示し、完成コードは学習者が答え合わせを依頼したときに提示する。
7. テストとコードレビューを行う。
8. Java版・TypeScript版の共通点と相違点を説明する。
9. `/record-learning`（Codexのスキル呼び出し形式に応じて `$record-learning`）で進捗を記録する。

### 管理ファイル案

```text
learning-workspace/
├── AGENTS.md
├── learning/
│   ├── roadmap.md
│   ├── progress.md
│   └── comparisons.md
├── java/
│   └── 各練習用アプリ/
└── typescript/
    └── 各練習用アプリ/
```

ディレクトリ構成は今回の提案。比較メモは `comparisons.md` に手動で記録するか、進捗記録に含める。既存の `/record-learning` は、会話・進捗メモ・Git状態を確認し、`learning/progress.md` のみ更新する方針を維持する。

## 8. 学習記録テンプレート

```markdown
### 学習日：YYYY-MM-DD
- アプリ：
- 言語：Java / TypeScript
- 学習段階：準備 / 20% / 40% / 60% / 復習
- 技術フェーズ：Phase 1〜5
- 今回の課題：
- テスト担当・テスト観点：
- テスト実行結果・未検証項目：
- 自分の担当：
- AIの担当：
- 実装済みの内容：
- 動作確認済みの内容：
- 理解・達成できたこと：
- JavaとTypeScriptの共通点：
- JavaとTypeScriptの相違点：
- 言語に依存しない知識：
- まだ説明できないこと：
- 次回取り組む内容：
```

実装済み・動作確認済み・学習目標達成を区別して記録する。

## 9. 学習開始時の進捗チェックリスト

| アプリ | Java版 | TypeScript版 | 比較・振り返り |
|---|---|---|---|
| タスク管理 | 未確認 | 未確認 | 未確認 |
| 読書記録 | 未確認 | 未確認 | 未確認 |
| 備品貸出 | 未確認 | 未確認 | 未確認 |
| 在庫管理 | 未確認 | 未確認 | 未確認 |
| 注文キャンセル | 未確認 | 未確認 | 未確認 |

| 追加シリーズ（TypeScript） | 実装 | Playwright | 振り返り |
|---|---|---|---|
| Markdown → Mermaid | 未確認 | 未確認 | 未確認 |
| Mermaid → ER図 | 未確認 | 未確認 | 未確認 |
| 統合ツール | 未確認 | 未確認 | 未確認 |

既存の実装・進捗メモ・Git差分を確認してから更新する。未確認は未着手を意味しない。

## 10. 学習の到達目標

- JavaとTypeScriptで同じ業務仕様を読み解き、実装方法を考えられる。
- AIが生成したコードについて、処理の流れ、責務、問題点を説明できる。
- 仕様に合った実装かどうかをテストによって検証できる。
- 6割程度の担当課題を自力で実装できる。
- ローカル開発からクラウド公開までの仕組みを理解する。
- 新しい言語やフレームワークにも、既存の設計知識を応用できる。

## 11. 参考資料

- 2026年12月3日のJava学習計画・メンターエージェント検討
- 今回のTypeScriptバックエンド技術選定・Phase 1〜5の検討
- [TypeScript公式](https://www.typescriptlang.org/docs/)
- [Hono公式](https://hono.dev/docs/)
- [React公式](https://react.dev/)
- [Vite公式](https://vite.dev/guide/)
- [Cloudflare Workers公式](https://developers.cloudflare.com/workers/)
- [Cloudflare D1公式](https://developers.cloudflare.com/d1/)
- [PostgreSQL公式](https://www.postgresql.org/docs/)
- [Drizzle公式](https://orm.drizzle.team/docs/overview)
- [Vitest公式](https://vitest.dev/guide/)
- [Playwright公式](https://playwright.dev/docs/intro)
- [Mermaid公式](https://mermaid.js.org/)
- 今回提示されたMarkdown → Mermaid → ER図の3段階の学習案

公式資料は今後の学習用リンクとして掲載。今回、個別のバージョンや料金、実際のデプロイ可否の再検証は行っていない。
