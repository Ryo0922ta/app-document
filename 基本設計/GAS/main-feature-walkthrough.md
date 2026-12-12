# 解答用紙 GAS のメイン機能を読む

この機能は、**試験用のシートを準備する処理**と、**問題文を解析して解答欄を出力する処理**に分かれます。シートの新設時に初期パーツを配置する処理と、大問の配置を確定する処理は、どちらも `commitDraft_()` を通じて「出力」と「配置データ」を更新します。

| シート | 役割 |
| --- | --- |
| 基本パーツ | 考査見出し・得点枠・年組氏名欄のひな形を持つ。 |
| 出力 | 解答用紙として見えるセルの値、結合、罫線、書式を持つ。 |
| 配置データ | パーツの ID、内容、配置範囲、出力セルとの照合に使う指紋を持つ。 |

## ① シートを準備する

試験ごとにひな形のスプレッドシートをコピーします。「基本パーツ」または「出力」が不足している場合は、Apps Script エディタから `setupSheets()` を実行します。

```mermaid
sequenceDiagram
    actor Maintainer as 保守担当者
    participant Setup as GAS の初期設定
    participant Book as スプレッドシート
    participant Draft as DraftSheet.js
    participant Commit as 共通の確定処理
    participant API as Sheets API

    Maintainer->>Setup: Apps Script エディタで setupSheets を実行
    Setup->>Book: 基本パーツの有無を確認
    alt 基本パーツがない
        Setup->>Book: シートと見出しを作成
    else B3 の見出しが旧形式の「順番」
        Setup->>Book: B3 を「配置の左上セル」に更新
    end

    Setup->>Book: 出力の有無を確認
    alt 出力がある
        Setup-->>Maintainer: セットアップ結果を表示
    else 出力がない
        Note over Setup,Commit: ドキュメントロックを取得し、出力の有無を再確認
        Setup->>Draft: readDraft_
        Draft-->>Setup: 既存パーツ、または初期化した空の配置データ
        alt 既存パーツが残っている
            Setup-->>Maintainer: 出力を作らずエラーを返す
        else 配置データが空
            Setup->>Book: 基本パーツのひな形を読み、出力を新設
            Setup->>Book: B4 横向けのセル寸法と用紙範囲を設定し、変更を反映
            opt グリッド設定に成功
                Setup->>Commit: commitDraft_ で初期パーツ3種を確定
                Commit->>API: 対象範囲を読み取り、一括描画
                Commit->>Draft: 配置範囲と照合用の指紋を保存
            end
            alt 確定に成功
                Commit-->>Setup: 確定完了
                Setup-->>Maintainer: 作成結果を表示
            else 新規出力の設定または確定に失敗
                Setup->>Book: 今回新設した出力を削除
                Setup-->>Maintainer: エラーを返す
            end
        end
    end
```

読むときは、`setupSheetsLogged_()` の **「出力がない」分岐**から始めます。`previous` が保存済みの状態、`next` が今回配置したい状態です。初期パーツ3種を作って `commitDraft_(next, null, previous)` に渡すところまで追うと、②の確定処理に合流します。`readDraft_()` は初回に空の「配置データ」を作る場合があるので、呼び出し側から保存処理が見えなくても本体まで確認してください。 [初期設定](../../../../../create-answer-paper-gas/backend/setup/SetupSheets.js#L1) · [配置データの読取](../../../../../create-answer-paper-gas/backend/sheets/DraftSheet.js#L28)

## ② パーツ編集から問題文を解析し、解答欄を出力する

「パーツ編集」→「パネルを開く」で開くのは、シート上のセルを選べる **モードレスダイアログ** です。現行コードでモーダルを使うのは削除確認画面です。 [ダイアログの実装](../../../../../create-answer-paper-gas/backend/entrypoints/Dialogs.js#L4)

```mermaid
sequenceDiagram
    actor User as 利用者
    participant UI as Sheets メニューと GAS の起動口
    participant Panel as パーツ編集パネル
    participant Analysis as DocumentAnalysis.js
    participant Placement as QuestionPlacement.js
    participant Output as 共通の確定処理
    participant Sheets as 出力と配置データ

    User->>UI: シートを開く
    UI->>UI: onOpen でパーツ編集メニューを登録
    User->>UI: パネルを開く
    UI->>Panel: showPartEditor でモードレス表示
    Note over Panel,Sheets: 起動時にパーツ一覧とひな形を取得し、配置用キャッシュを準備

    User->>Panel: 問題文を入力し「小問を解析」を押す
    Panel->>Analysis: analyzeDocumentText
    Analysis-->>Panel: 大問・小問・枠数・ラベル・判定根拠
    Panel->>Analysis: previewAnalyzedDocument
    Analysis-->>Panel: 解答欄の列幅と行構成
    Panel-->>User: 解析結果と解答欄プレビューを表示

    User->>Panel: 大問を選び「選んだ大問を出力に配置」を押す
    Panel->>Placement: importAnalyzedDocument（previewOnly=true）
    Placement->>Sheets: 配置データを読み、実セルまたはキャッシュから候補を計算
    Placement-->>Panel: 候補のセル範囲と配置候補の署名
    Note over User,Placement: 大問番号が重複する場合は置き換え確認。空きがなければ位置を指定して候補を再確認

    User->>Panel: 「この位置に配置」を押す
    Panel->>Placement: importAnalyzedDocument（previewOnly=false、署名付き）
    Placement->>Output: 入力を再検証し、commitDraft_ を呼ぶ
    Output->>Sheets: 実セルを読み、配置範囲を再照合
    alt 条件が変わった
        Output-->>Placement: エラーを返す
        Placement-->>Panel: 配置を中止し、再確認を案内
    else 配置できる
        Output->>Sheets: batchUpdate で対象範囲を描画
        Output->>Sheets: 配置範囲と指紋を保存
        Output-->>Placement: 確定完了
        Placement-->>Panel: 配置結果を返す
        Panel-->>User: 完了を表示し、一覧を再取得
    end
```

**解答欄プレビュー**は「どんな枠を作るか」を決める処理です。**配置候補の確認**は「どのセルに置けるか」を調べる処理です。枠の形が正しくても、候補のセルがすでに埋まっていれば配置できません。この2つを分けて追うと、画面から GAS に複数回リクエストする理由が分かります。

## 実装を読む順番

### 1. 画面のボタンからサーバー関数まで追う

**読むファイル（上から順に）**

- [`frontend/html/PartEditor.html`](../../../../../create-answer-paper-gas/frontend/html/PartEditor.html#L60) — 「小問を解析」「選んだ大問を出力に配置」のボタンとイベント
- [`frontend/js/PartEditor.js.html`](../../../../../create-answer-paper-gas/frontend/js/PartEditor.js.html#L224) — `analyzeWholeDocument()` から候補確認・確定までの画面側の処理

`analyzeWholeDocument()` → `scheduleAnswerPreview()` → `saveAnalyzedDocument()` → `showPlacementChoice()` → `submitPlacement()` の順に読みます。これは画面操作に沿った読む順番で、`submitPlacement()` は候補確認と確定の両方で呼ばれます。まず、各 `google.script.run` で**何を送り、成功時に画面のどの状態が変わるか**を確認します。`submitPlacement()` は基本パーツや編集でも共通なので、初読では末尾の `importAnalyzedDocument(payload)` に進む分岐を追います。

### 2. 短い問題文を使って、解析結果の形をつかむ

**読むファイル（上から順に）**

- [`backend/questions/DocumentAnalysis.js`](../../../../../create-answer-paper-gas/backend/questions/DocumentAnalysis.js#L13) — `analyzeDocumentTextLogged_()` → `analyzeMajorBlock_()` → `analyzeLeaf_()`

```text
大問3
(1) ①～③に入る用語を答えなさい。
(2) 理由を書きなさい。
```

現行コードでこの入力を確認すると、大問3の `groups` に次の2件が入ります。

| 小問 | `labels` | `frameCount` | `pattern` |
| --- | --- | ---: | --- |
| `3-(1)` | `①`、`②`、`③` | 3 | 小問複合枠 |
| `3-(2)` | 空 | 1 | 記述欄 |

`analyzeDocumentTextLogged_()` が大問を切り出し、`analyzeMajorBlock_()` が小問に分け、`analyzeLeaf_()` が記号・枠数・判定根拠を決めます。正規表現を全部読む前に、**どの段階で `groups` の1件が作られるか**をつかみます。

### 3. 枠数がセルの寸法に変わるところを読む

**読むファイル（上から順に）**

- [`backend/questions/DocumentAnalysis.js`](../../../../../create-answer-paper-gas/backend/questions/DocumentAnalysis.js#L48) — `previewAnalyzedDocument()` でプレビューの戻り値を確認
- [`backend/questions/AnswerLayout.js`](../../../../../create-answer-paper-gas/backend/questions/AnswerLayout.js#L26) — `answerRowLayout_()` と `questionAnswerLayout_()` で枠の寸法を計算
- [`backend/sheets/OutputSheet.js`](../../../../../create-answer-paper-gas/backend/sheets/OutputSheet.js#L265) — `drawQuestion_()` で同じレイアウトをセル描画に使用

`previewAnalyzedDocument()` から `answerRowLayout_()` と `questionAnswerLayout_()` に進みます。前者は小問を番号・ラベル・解答枠に分け、後者は大問全体の行構成と高さを決めます。上の例では幅33列のうち番号欄が2列です。縦並びの高さは、見出し1行と小問2行ずつで合計5行になります。

最後に `drawQuestion_()` を開き、出力でも `questionAnswerLayout_()` を呼んでいることを確認します。ここまで追えば、プレビューで見た列分割が Sheets にどう反映されるかを説明できます。

### 4. 候補確認と確定を、同じ入力で読み比べる

**読むファイル（上から順に）**

- [`backend/questions/QuestionPlacement.js`](../../../../../create-answer-paper-gas/backend/questions/QuestionPlacement.js#L8) — `importAnalyzedDocumentLogged_()` で `previewOnly` の分岐を比較
- [`backend/output/PlacementPlan.js`](../../../../../create-answer-paper-gas/backend/output/PlacementPlan.js#L280) — `outputPlan_()` と `outputPlanSignature_()` で候補範囲と署名を生成

`importAnalyzedDocumentLogged_()` では、画面から受け取った `questions[].groups` を保存用の `parts[].rows` に組み替えます。前半の入力検証を確認したら、`previewOnly` で分岐する箇所に進みます。

- **候補確認**では `outputPlan_()` が既存パーツとセルの空きを見て、追加・削除する矩形を計画します。画面には候補範囲と、その計画を確定時に照合するための署名が返ります。
- **確定**では最新の配置データを読み直し、候補の署名を `commitDraft_()` に渡します。そこから `updateOutputParts_()` が実セルを再照合します。同じ大問番号を置き換える確認には、配置候補の署名とは別に、既存パーツの内容を照合する値を使います。

### 5. 最後に、書き込みの順序と失敗時の復旧を読む

**読むファイル（上から順に）**

- [`backend/parts/PartEditing.js`](../../../../../create-answer-paper-gas/backend/parts/PartEditing.js#L60) — `commitDraft_()` で配置データを検証し、出力更新を呼び出す
- [`backend/output/OutputUpdate.js`](../../../../../create-answer-paper-gas/backend/output/OutputUpdate.js#L43) — `updateOutputParts_()` で再照合、更新、復旧の順番を確認
- [`backend/sheets/OutputSheet.js`](../../../../../create-answer-paper-gas/backend/sheets/OutputSheet.js#L145) — `outputDrawRequests_()` で Sheets API の要求を組み立てる
- [`backend/sheets/DraftSheet.js`](../../../../../create-answer-paper-gas/backend/sheets/DraftSheet.js#L59) — `writeDraft_()` で配置データをシートに保存

`commitDraft_()` → `updateOutputParts_()` → `outputDrawRequests_()` の順に追います。`outputDrawRequests_()` は描画関数が指定したセル結合・値・書式・罫線を API リクエストに変換します。一括更新が終わると、配置後のセル状態から照合用の指紋を作り、「配置データ」に保存します。

特に見るべきなのは、**出力の描画が成功し、配置データの保存で失敗した場合**です。2つの書き込みにまたがるため、コードは変更前の情報から復旧を試みます。`catch` を読む前に、`outputTouched` と `draftTouched` がどの時点で立つかを確認すると、復旧対象を判断している理由が分かります。

## 読んだ内容をテストで確かめる

| 読むテスト | 確かめること |
| --- | --- |
| [setup-sheets-cases.js](../../../../../create-answer-paper-gas/tests/setup-sheets-cases.js) | 再実行で初期パーツを再配置しないこと。配置に失敗した場合は作成途中の出力を取り除くこと。 |
| [document-analysis-cases.js](../../../../../create-answer-paper-gas/tests/document-analysis-cases.js) | 大問12件、小問26件、84枠の解析結果と期待値が一致すること。 |
| [answer-preview-cases.js](../../../../../create-answer-paper-gas/tests/answer-preview-cases.js) | プレビューと描画の枠数、ラベル、順番、幅が一致すること。 |
| [output-update-cases.js](../../../../../create-answer-paper-gas/tests/output-update-cases.js) | セルが競合したときに更新を止めること。配置データの保存に失敗したときに復旧を試みること。 |

読み終えたら、**「上の大問3が4枠になる根拠」「候補を表示したあとにセルが埋まった場合に止める場所」「出力と配置データを保存する順序」**を、関数名を挙げて説明できるか確認してください。

表の4本と、配置候補・確定中の待機表示を扱う [placement-timeout-cases.js](../../../../../create-answer-paper-gas/tests/placement-timeout-cases.js) は、ローカルで実行し、すべて成功することを確認しました。
