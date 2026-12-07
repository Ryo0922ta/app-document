# Graph Report - feature-devlop-create-answer-paper  (2026-12-08)

## Corpus Check
- Corpus is ~1,816 words - fits in a single context window. You may not need a graph.

## Summary
- 40 nodes · 71 edges · 7 communities (5 shown, 2 thin omitted)
- Extraction: 96% EXTRACTED · 4% INFERRED · 0% AMBIGUOUS · INFERRED: 3 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Base commit: `3a3d0e88`
- The scan includes the current working-tree edits to the GAS basic design.
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- GAS の準備と配置操作
- GAS の出力更新と応答時間
- Next.js エディタとファイル出力
- GAS 改善チケット
- 設問と解答欄のテストケース
- 設計文書の索引と調査ルール
- リポジトリ概要

## God Nodes (most connected - your core abstractions)
1. `解答用紙GAS 基本設計` - 14 edges
2. `解答用紙GAS 操作手順` - 7 edges
3. `解答用紙エディタ 基本設計` - 7 edges
4. `問題文解析と配置` - 7 edges
5. `解答用紙GASの改善チケット` - 5 edges
6. `パーツ編集パネル` - 5 edges
7. `配置と削除時の照合` - 5 edges
8. `基本パーツシート` - 5 edges
9. `Fabricキャンバス` - 5 edges
10. `実シートでの結合テスト最低5回` - 5 edges

## Surprising Connections (you probably didn't know these)
- `解答用紙作成アプリのドキュメント` --references--> `解答用紙GAS 基本設計`  [EXTRACTED]
  index.md → 基本設計/GAS/解答用紙GAS_基本設計.md
- `解答用紙作成アプリのドキュメント` --references--> `解答用紙GAS 操作手順`  [EXTRACTED]
  index.md → 基本設計/GAS/解答用紙GAS_操作手順.md
- `解答用紙作成アプリのドキュメント` --references--> `解答用紙エディタ 基本設計`  [EXTRACTED]
  index.md → 基本設計/next.js/解答用紙エディタ_基本設計.md
- `問題文からの自動取込` --semantically_similar_to--> `問題文解析と配置`  [INFERRED] [semantically similar]
  基本設計/next.js/解答用紙エディタ_基本設計.md → 基本設計/GAS/解答用紙GAS_基本設計.md
- `設問順の期待解答欄の枠数とラベル` --conceptually_related_to--> `問題文解析と配置`  [INFERRED]
  基本設計/GAS/テストケース.md → 基本設計/GAS/解答用紙GAS_基本設計.md

## Communities (7 total, 2 thin omitted)

### Community 0 - "GAS の準備と配置操作"
Cohesion: 0.31
Nodes (10): setupSheets, パーツ編集パネル, 出力シート, 問題文解析と配置, 基本パーツシート, 別シートで仕上げて印刷, 問題文から大問を追加, 基本パーツを追加・編集する (+2 more)

### Community 1 - "GAS の出力更新と応答時間"
Cohesion: 0.43
Nodes (7): GAS 実装の参照先, 実シート上の応答時間計測, 確定から完了表示までの現行目標3.5秒, 解答用紙GAS 基本設計, 配置と削除時の照合, 配置データ, 配置済みのパーツを削除する

### Community 2 - "Next.js エディタとファイル出力"
Cohesion: 0.57
Nodes (7): Fabricキャンバス, PDF出力, Word文書出力, ブラウザ内でのファイル生成, レイアウトの永続化制約, 問題文からの自動取込, 解答用紙エディタ 基本設計

### Community 3 - "GAS 改善チケット"
Cohesion: 0.60
Nodes (6): 5秒以内を候補とする応答時間の検証, パーツ編集画面の改善, 保留中の解答欄カスタマイズシート, 基本パーツシートの役割見直し, 実シートでの結合テスト最低5回, 解答用紙GASの改善チケット

### Community 4 - "設問と解答欄のテストケース"
Cohesion: 0.40
Nodes (5): IPA 基本情報技術者試験シラバス, サンプル問題JSON収録の大問1〜3, 補作した大問4〜12, 解答用紙GAS テストケース, 設問順の期待解答欄の枠数とラベル

## Knowledge Gaps
- **6 isolated node(s):** `このリポジトリでの作業ルール`, `sorce_tree_test`, `GAS 実装の参照先`, `保留中の解答欄カスタマイズシート`, `サンプル問題JSON収録の大問1〜3` (+1 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 6 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **2 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `解答用紙GAS 基本設計` connect `GAS の出力更新と応答時間` to `GAS の準備と配置操作`, `GAS 改善チケット`, `設計文書の索引と調査ルール`?**
  _High betweenness centrality (0.418) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `問題文解析と配置` (e.g. with `設問順の期待解答欄の枠数とラベル` and `問題文からの自動取込`) actually correct?**
  _`問題文解析と配置` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `このリポジトリでの作業ルール`, `sorce_tree_test`, `GAS 実装の参照先` to the rest of the system?**
  _6 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `問題文解析と配置` connect `GAS の準備と配置操作` to `GAS の出力更新と応答時間`, `Next.js エディタとファイル出力`, `設問と解答欄のテストケース`?**
  _High betweenness centrality (0.264) - this node is a cross-community bridge._
- **Why does `解答用紙作成アプリのドキュメント` connect `設計文書の索引と調査ルール` to `GAS の準備と配置操作`, `GAS の出力更新と応答時間`, `Next.js エディタとファイル出力`?**
  _High betweenness centrality (0.241) - this node is a cross-community bridge._
