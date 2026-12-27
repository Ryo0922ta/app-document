# 学習成果レポートの使い方

登録済みのTypeScriptアプリまたは資料の作業ツリーで、Codexに次のように依頼します。

- `$create-learning-report` で未記録の候補を確認
- `$create-learning-report 読書記録のCRUDだけ` で機能を指定
- `$create-learning-report 2026年12月15日から22日のテスト設計` で期間とテーマを指定
- `$create-learning-report 25298c7以降、保存せず下書きのみ` でコミットと試行を指定

[参照設定](settings.md) と [半期目標](goals/2026-09.md) を使います。初回は2026年9月1日から12月27日までのTypeScriptアプリと文書が対象です。Javaは選択時だけ扱います。

質問は一つずつ表示され、スキップできます。下書きと保存先を確認して承認すると reports/ に連番付きの新しいMarkdownが作成されます。次回は過去のレポート冒頭の記録範囲を照合し、保留分も候補に含めます。半期振り返り用の summaries/ は必要になったときに使用します。
