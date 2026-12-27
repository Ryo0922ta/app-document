---
report_id: "001"
recorded_at: "2026-12-27T12:39:57+09:00"
period_start: "2026-09-01"
period_end: "2026-12-27"
projects: [sample-task-management, recordBooks]
topics: [TypeScript, API, テスト設計, AI活用]
previous_report: null
goal_reference: "../../goals/2026-09.md"
coverage: "inline:coverage-json"
---

# 学習成果レポート No.001　TypeScriptでのアプリ開発とテスト設計

**目次**　
[学習成果の概要](#学習成果の概要) 
[半期目標と進捗](#半期目標と進捗) 
[開発したアプリ](#開発したアプリ) 
[工夫したこと](#工夫したこと) 
[今後の目標](#今後の目標) 
[1on1報告用サマリー](#1on1報告用サマリー)

**詳細資料**　
[タスク管理アプリ](./01-タスク管理アプリ.md) ｜ [読書記録アプリ](./02-読書記録アプリ.md) ｜ [テスト設計の工夫](./03-テスト設計の工夫.md) ｜ [AI活用と学習環境](./04-AI活用と学習環境.md)

**対象期間**　2026年9月1日〜12月27日　｜　**1on1**　中間報告を1回実施（一部報告済み）

## 学習成果の概要

業務で学んだテスト設計とAIの活用方法を、TypeScriptで2つのアプリを作りながら試した。HonoでのAPI実装とバックエンドのテストを自分の担当にし、Reactの画面実装は主にAIに任せた。

特に力を入れたのは、**検出したい不具合から逆算してテストを設計すること**。例えば、APIとデータベースの取得結果を比較するだけでは、両方が同じ誤った順序でもテストが通る。そこで、仕様で求めるIDの順序を直接検証するテストを追加した。

## 半期目標と進捗

| [半期の学習目標](../../goals/2026-09.md) | 今回の成果 |
|---|---|
| 業務で学んだ技術の自主的な復習 | 設計書とテスト仕様書を対応付け、単体・結合・画面操作のテストを実践した |
| 別言語での応用 | TypeScript、Vite、React、Honoで2つのアプリを開発し、APIとテストを実装した |

両目標とも、ローカルでの開発という **middle相当の技術的な成果** がある。1on1での報告は一部まで。デプロイは未実施で、公開できる状態かどうかも確認が残る。

## 開発したアプリ

| 開発内容と担当の詳細 | 確認できた成果 | 状況 |
|---|---|---|
| [タスク管理アプリ](./01-タスク管理アプリ.md) | 一覧の絞り込みを実装。Vitest 5件、Playwright 2件が成功 | 対象課題を完了 |
| [読書記録アプリ](./02-読書記録アプリ.md) | タイトルの登録・一覧・詳細・更新・削除を実装。項目拡張後のAPIテストは15件中12件成功 | 3件の失敗を記録。再確認が必要 |

## 工夫したこと

- [テスト設計の工夫](./03-テスト設計の工夫.md)では、4つの観点での分類と、仕様から検証内容を決めた例を紹介する。
- [AI活用と学習環境](./04-AI活用と学習環境.md)では、AIの手本から自分で実装するまでの流れと、学習支援用に作成した3つのSkillを紹介する。

## 今後の目標

2027年3月までに **highの達成** を目指す。読書記録アプリの項目拡張を完了し、更新・削除を含むテストを再実行する。主要な画面操作を確認した後、Cloudflareなどで第三者が試せる状態にして1on1で報告する。

## 1on1報告用サマリー

今回はTypeScriptで2つのアプリを作り、バックエンドとテストを中心に担当しました。業務で得た気づきをもとに、どんな不具合を見つけたいかを先に書いてからテストを考えるようにしました。読書記録アプリでは、項目追加後のテストに修正が残っています。3月までに動作を確認し、実際に触っていただける状態にする予定です。

<!-- coverage-json
[
  {
    "target": "typescript-app",
    "commit": "e17f3ae9a59ba7644b075ea27e1dddb5a80cd041",
    "topic": "02-03 CRUD・項目拡張・テスト",
    "whole_file": false,
    "files": [
      "82fef28268e25e81d21bb8cbb4635dcc78d034217967da1090d383eb035839a8",
      "5aa3e32f5dafeeb8ecb48d61bc5ac13d89f08bf7f803d9341fb3a118637efa05",
      "88671c03bc33fb42020e5301efde01d2420faa10c7686cbd149705c649fe4b4b",
      "9d04c556f72e97aca72fb044c07fdc047208e26209542307a32ac494cea72531",
      "83b102c536de8ef3055b108c553c0f7e420228d9e1630c4057f51d99e470a015",
      "dcfcf2e5a925fea617c114bbe18b9fccde624212ecfa28ba9b49941534634d2a",
      "4387edda267ab1d1b08d64ea99f6ffa75bba1c58a2f18a43eb629cdfdb2c5b94"
    ]
  },
  {
    "target": "typescript-app",
    "commit": "e17f3ae9a59ba7644b075ea27e1dddb5a80cd041",
    "topic": "01-04 分担・学習・検証記録",
    "whole_file": false,
    "files": [
      "e3f383d9866d24ea3dd19816ce24eb767c2e56f47a90c2542298186a3d4466eb",
      "f960724600bde689ebc305c4d8672a801b3a64fde5d2e6e1b1d010bb60b89635"
    ]
  },
  {
    "target": "typescript-app",
    "commit": "25298c7aaee9219d855e4e43ce02b42e097a8f54",
    "topic": "02-03 CRUD・項目拡張・テスト",
    "whole_file": false,
    "files": [
      "df322a87a6fa0d38a82ff8b53f39011c2ead3d5dd0f43ade4b04e301d91dc2ce",
      "519cf77c2c5528f24262a20fff3ce7b4a1d5fc25d929415e7acffc654c9f4178",
      "88671c03bc33fb42020e5301efde01d2420faa10c7686cbd149705c649fe4b4b",
      "9d04c556f72e97aca72fb044c07fdc047208e26209542307a32ac494cea72531",
      "4387edda267ab1d1b08d64ea99f6ffa75bba1c58a2f18a43eb629cdfdb2c5b94",
      "a7badc8c45d88f1578655619e9a361be19b38f3613464e919b00e4cc29e71123",
      "f493b37397644e1756aec9bf2e369032b34eca311b84992260be919a1f30e499",
      "df561c6e25c6571be4099ea1221beebd2db710d5e9bf92e02c070fd7f1bf16d6",
      "f99e71b3150251843d323dd1ab41ea575f2dfe2521dfaf3989e170ddd8de5ebc",
      "f1f3a55eff04b29318c73a9f3d4e3b71057173d2098053b75bd24d105122938c",
      "f85092184c5d7ef389c58f549a3cc324f94519bd0ab266ad546ee8ad9716f30f",
      "8976b242238167ee2ab6e8805113494289a0eff8138a4a1a97b5ea8bc1172eb2",
      "f254e44eb7f19e57fa005f63db7eadfdcfbaaa91bc5666f95612d22b2405fdf0"
    ]
  },
  {
    "target": "typescript-app",
    "commit": "25298c7aaee9219d855e4e43ce02b42e097a8f54",
    "topic": "01-04 分担・学習・検証記録",
    "whole_file": false,
    "files": [
      "e3f383d9866d24ea3dd19816ce24eb767c2e56f47a90c2542298186a3d4466eb",
      "f960724600bde689ebc305c4d8672a801b3a64fde5d2e6e1b1d010bb60b89635"
    ]
  },
  {
    "target": "typescript-app",
    "commit": "4b159f03fca1afdaf2c720096ed46a6ef8dacac5",
    "topic": "02-03 CRUD・項目拡張・テスト",
    "whole_file": false,
    "files": [
      "3b45b93abf0308a1b83eee77b07e2d53815195298e1ce8b429bb799bebe59a1f",
      "9dfc3e38b4f9417bada6ae40c1cfb4116ccbaa8117a10608f77ea60ba1c01afb",
      "df322a87a6fa0d38a82ff8b53f39011c2ead3d5dd0f43ade4b04e301d91dc2ce",
      "01ea5e4ae5b30c8268595eab2004ba26c56cccce5509a4c6d7066848bbdc95b2",
      "519cf77c2c5528f24262a20fff3ce7b4a1d5fc25d929415e7acffc654c9f4178",
      "2bad72d617c9fdf7bf2dc42157a480f4df6a8aee3862d14b2a327bc18a4257b4",
      "f4c5e1c1520b4d4effc72c42978964be5bb7e81c7dfc3692097ee531336c5547",
      "8189a24f8f530d3254e12bda60220a01c420712f88a0a6ab2f6c54e75f9db862",
      "82fef28268e25e81d21bb8cbb4635dcc78d034217967da1090d383eb035839a8",
      "5aa3e32f5dafeeb8ecb48d61bc5ac13d89f08bf7f803d9341fb3a118637efa05",
      "463b622be3f208b8830b5dc4bd0e615e1b413f2301dc523c4be0ce9b394491d6",
      "88671c03bc33fb42020e5301efde01d2420faa10c7686cbd149705c649fe4b4b",
      "9d04c556f72e97aca72fb044c07fdc047208e26209542307a32ac494cea72531",
      "4387edda267ab1d1b08d64ea99f6ffa75bba1c58a2f18a43eb629cdfdb2c5b94",
      "a7badc8c45d88f1578655619e9a361be19b38f3613464e919b00e4cc29e71123",
      "f493b37397644e1756aec9bf2e369032b34eca311b84992260be919a1f30e499",
      "765339b52535946907e898147c601976a7c8b8d0624e9fb5a9e0ffad866add7e",
      "df561c6e25c6571be4099ea1221beebd2db710d5e9bf92e02c070fd7f1bf16d6",
      "f99e71b3150251843d323dd1ab41ea575f2dfe2521dfaf3989e170ddd8de5ebc",
      "f1f3a55eff04b29318c73a9f3d4e3b71057173d2098053b75bd24d105122938c",
      "f85092184c5d7ef389c58f549a3cc324f94519bd0ab266ad546ee8ad9716f30f",
      "02e43b2ea4167dcc9e0f45ed7418f75e70a6b331bc30a874b985cf2e0ffb46c5",
      "af42d83422509d9f097a50d07c0ad58854226837ba6ac580b7b7fea7424b7082",
      "5909001d6bb8ec23fa52e9750d8f805a28dc5f49ec40eb7d8e7d1715740c95f8"
    ]
  },
  {
    "target": "typescript-app",
    "commit": "4b159f03fca1afdaf2c720096ed46a6ef8dacac5",
    "topic": "01 絞り込み・API・画面テスト",
    "whole_file": false,
    "files": [
      "94c2678652519a33bc50c3a38504c3c5bc7847079659b48bfb419a3f993bcf77",
      "374fe65e56a3d0a7c540eb5ded38e80b8bc556c18402447c6df891b526f4b0e8",
      "5f91264b59e12a607701cd469fa0fa6a055d1b65d3e27b0ff9a286b35fe3cc14",
      "221e6c5b2b099c63a5c55fdb2db48076df57ccf7e18c75cc4be538238a8336b8"
    ]
  },
  {
    "target": "typescript-app",
    "commit": "4b159f03fca1afdaf2c720096ed46a6ef8dacac5",
    "topic": "01-04 分担・学習・検証記録",
    "whole_file": false,
    "files": [
      "e3f383d9866d24ea3dd19816ce24eb767c2e56f47a90c2542298186a3d4466eb",
      "f960724600bde689ebc305c4d8672a801b3a64fde5d2e6e1b1d010bb60b89635"
    ]
  },
  {
    "target": "typescript-app",
    "commit": "c67e847a88c97466e776d56fe7d8a7e70f2186fb",
    "topic": "01-04 分担・学習・検証記録",
    "whole_file": false,
    "files": [
      "e3f383d9866d24ea3dd19816ce24eb767c2e56f47a90c2542298186a3d4466eb"
    ]
  },
  {
    "target": "typescript-app",
    "commit": "c67e847a88c97466e776d56fe7d8a7e70f2186fb",
    "topic": "02-03 CRUD・項目拡張・テスト",
    "whole_file": false,
    "files": [
      "9d04c556f72e97aca72fb044c07fdc047208e26209542307a32ac494cea72531",
      "7e9d87773710916d76dc369cef5be15680aa867cc0a7c85cb2ba4c42a7c4b260",
      "dcfcf2e5a925fea617c114bbe18b9fccde624212ecfa28ba9b49941534634d2a",
      "4387edda267ab1d1b08d64ea99f6ffa75bba1c58a2f18a43eb629cdfdb2c5b94",
      "ae1627e2dbd420010725e17d582570d8622fd41118b9ca73dd760c8c067740d3",
      "883046b11d8d049636fa9c72821bb8b22aa96d6725bc231c6bac6250909ad184",
      "f254e44eb7f19e57fa005f63db7eadfdcfbaaa91bc5666f95612d22b2405fdf0",
      "b8f914858f81bcb02c2bff1c9551bc81e4dab7770de160f12a6bc9a75c4a777d",
      "d2cc702fad588ab7f8510aa6cd8e907c52302b6de31520f24f64f4f4477a3ba6"
    ]
  },
  {
    "target": "typescript-app",
    "commit": "c9f822965a76e055dcd1f0a7192898571749fdfd",
    "topic": "01-04 分担・学習・検証記録",
    "whole_file": false,
    "files": [
      "e3f383d9866d24ea3dd19816ce24eb767c2e56f47a90c2542298186a3d4466eb"
    ]
  },
  {
    "target": "typescript-app",
    "commit": "c9f822965a76e055dcd1f0a7192898571749fdfd",
    "topic": "02-03 CRUD・項目拡張・テスト",
    "whole_file": false,
    "files": [
      "883046b11d8d049636fa9c72821bb8b22aa96d6725bc231c6bac6250909ad184",
      "0d10e061854ee7606a5f850637e877542abfc68832d01b463a6cca429aa3a79e",
      "c9c2903c52cf8369591f619dd70c3c1eb55be16b2ca80c37414b995e9dd44c6f",
      "bd27ac1d88074c17194fd492b786f71cfa809c502792ebfc50f348c0d9097e9e",
      "a7badc8c45d88f1578655619e9a361be19b38f3613464e919b00e4cc29e71123",
      "ebc4a915d8fcb7ff188285f0b3f4d985f302fb991fa2c3bf799ccf19ca74eeef",
      "765339b52535946907e898147c601976a7c8b8d0624e9fb5a9e0ffad866add7e",
      "df561c6e25c6571be4099ea1221beebd2db710d5e9bf92e02c070fd7f1bf16d6",
      "f99e71b3150251843d323dd1ab41ea575f2dfe2521dfaf3989e170ddd8de5ebc",
      "f85092184c5d7ef389c58f549a3cc324f94519bd0ab266ad546ee8ad9716f30f",
      "7f8169a4d9205b8b7fc598d49cd076a17dddd026249e80dfbd094776501a8a59",
      "0569c531e0dedbdb61b5f961e89f0198cf515f6cfd374e4501f2301aeda4907d",
      "02e43b2ea4167dcc9e0f45ed7418f75e70a6b331bc30a874b985cf2e0ffb46c5",
      "f254e44eb7f19e57fa005f63db7eadfdcfbaaa91bc5666f95612d22b2405fdf0"
    ]
  },
  {
    "target": "typescript-app",
    "commit": "5678af35c92217bcdd5df3838827a37a4ba7294c",
    "topic": "01-04 分担・学習・検証記録",
    "whole_file": false,
    "files": [
      "e3f383d9866d24ea3dd19816ce24eb767c2e56f47a90c2542298186a3d4466eb"
    ]
  },
  {
    "target": "typescript-app",
    "commit": "5678af35c92217bcdd5df3838827a37a4ba7294c",
    "topic": "02-03 CRUD・項目拡張・テスト",
    "whole_file": false,
    "files": [
      "c4806ec7bccbb56a077704e503f9417917c52aa846b0740cb80a9898fca6d3e7",
      "1fed93d3bf66be35298f24cb3391fbc0ca9e12668a2c79740479e3f4cb166981",
      "88671c03bc33fb42020e5301efde01d2420faa10c7686cbd149705c649fe4b4b",
      "9d04c556f72e97aca72fb044c07fdc047208e26209542307a32ac494cea72531",
      "5de8a181356ab97ce308c6a05cfc9d60086785e4e834499612bbe00362c3d890",
      "83b102c536de8ef3055b108c553c0f7e420228d9e1630c4057f51d99e470a015",
      "d4e1acbbcd0ddf8aaf30ed14258c9c0d3f0314d02013f1bd2f886f05407c349e",
      "dcfcf2e5a925fea617c114bbe18b9fccde624212ecfa28ba9b49941534634d2a",
      "8b9039ea9bcce97aae7a4a4a75ded67f99217162ae1f9b13867095f03a288fb9"
    ]
  },
  {
    "target": "typescript-app",
    "commit": "3fd1ea6b679a049c3104647c9073977d86bd87d1",
    "topic": "02-03 CRUD・項目拡張・テスト",
    "whole_file": false,
    "files": [
      "c4806ec7bccbb56a077704e503f9417917c52aa846b0740cb80a9898fca6d3e7",
      "1fed93d3bf66be35298f24cb3391fbc0ca9e12668a2c79740479e3f4cb166981",
      "5de8a181356ab97ce308c6a05cfc9d60086785e4e834499612bbe00362c3d890",
      "0d10e061854ee7606a5f850637e877542abfc68832d01b463a6cca429aa3a79e",
      "c9c2903c52cf8369591f619dd70c3c1eb55be16b2ca80c37414b995e9dd44c6f",
      "bd27ac1d88074c17194fd492b786f71cfa809c502792ebfc50f348c0d9097e9e",
      "0569c531e0dedbdb61b5f961e89f0198cf515f6cfd374e4501f2301aeda4907d",
      "05dc6e268509a329d7ecc10ad743406d4d865d094eb96ca87ccfea5c088a6118"
    ]
  },
  {
    "target": "typescript-app",
    "commit": "b9233b667c8a4cfc31de4f8a947c756611825bed",
    "topic": "01-04 分担・学習・検証記録",
    "whole_file": false,
    "files": [
      "e3f383d9866d24ea3dd19816ce24eb767c2e56f47a90c2542298186a3d4466eb"
    ]
  },
  {
    "target": "typescript-app",
    "commit": "b9233b667c8a4cfc31de4f8a947c756611825bed",
    "topic": "01 絞り込み・API・画面テスト",
    "whole_file": false,
    "files": [
      "c4adb92f458a588701f4b72ff613670d09c7b8f8b71645a406c14bd4a8d15190",
      "dbe6037266e978169b60c67a7d35e7634d1d84e1154e5696f09700fa63d44377",
      "24333b25262e03048433fa13d4d0c52499b4881370b59a80fc6908684b130831",
      "514677e917f8a76daccc49f2ca8573acff8c6f112add0030518e1c97a5b8c5ad",
      "8054395e98667432028fe94f6acea30a8d4ce12ab7a14aced4bfb18d226844bb",
      "cdc43a4142afd17e14a082f68bbe69c8eac4c3d6163daf77b02be1030214408d",
      "358e15a84e71ff07efb6bb3b6805035bc4b159fe47783d1f9a7fe88c33f8eddb",
      "64b7a66b1afe2e08bf61b55a22ae691e262d510ca6c5d86b474f73cc96703e65",
      "dd00b1feb533adec61aaa31be0638de7ba61db011becc802c96044388673255c"
    ]
  },
  {
    "target": "typescript-docs",
    "commit": "7525dce2dab2c0b7315483fc49c7587fe4986023",
    "topic": "02-03 CRUD・項目拡張・テスト",
    "whole_file": false,
    "files": [
      "a6751b14caa87ff99a81ac3be44864b73697da0535daa43a7e2913d470e74212"
    ]
  },
  {
    "target": "typescript-docs",
    "commit": "85e9578a26df77356a5896502af8eb22737022b4",
    "topic": "02-03 CRUD・項目拡張・テスト",
    "whole_file": false,
    "files": [
      "9c5058d215323796eaa69a3b31741ab420b3538978ecbe3cae1691a3653f36ec",
      "a7a380f1f4b7bb6142e6bca2c642f8e7f7f2dd453aa89db65a8600e27b96529c",
      "a6751b14caa87ff99a81ac3be44864b73697da0535daa43a7e2913d470e74212"
    ]
  },
  {
    "target": "typescript-docs",
    "commit": "0c4d97247eb8b1d24088426890d493acbc75a262",
    "topic": "02-03 CRUD・項目拡張・テスト",
    "whole_file": false,
    "files": [
      "3332dd15f73721244acef5872dfa589b25ac0068da3b88c12e5bfedc1d3a8b85",
      "20053a8efca94a3c4dee9cd123419c8e2591caa2746fd0354a070908ee067dcf"
    ]
  },
  {
    "target": "typescript-docs",
    "commit": "ecbde7b561400ba842b77895d8ba7b7ea75b6c06",
    "topic": "02-03 CRUD・項目拡張・テスト",
    "whole_file": false,
    "files": [
      "f9600118db4abcc5f103fbc48699c71f1ba581b2d2074b8cc320c34756a9e692",
      "9fc8c8847cfbf491c068b45919f827054a7eb12b2c59dbc71b9d5a2eccbe355e",
      "20053a8efca94a3c4dee9cd123419c8e2591caa2746fd0354a070908ee067dcf",
      "3fce5d7a6d8c87eef673cf8beb83a44447ffef9a4f7c55aa0b95b33c292892a4",
      "6c99c33569d1f161ee8e11e89c986616f91f7d16527e76a7e433e5659ec3fac5",
      "9c5058d215323796eaa69a3b31741ab420b3538978ecbe3cae1691a3653f36ec",
      "a7a380f1f4b7bb6142e6bca2c642f8e7f7f2dd453aa89db65a8600e27b96529c"
    ]
  },
  {
    "target": "typescript-docs",
    "commit": "30d41510e29d9c6537a92f1abcfd41689b61d27c",
    "topic": "02-03 CRUD・項目拡張・テスト",
    "whole_file": false,
    "files": [
      "f9600118db4abcc5f103fbc48699c71f1ba581b2d2074b8cc320c34756a9e692",
      "9fc8c8847cfbf491c068b45919f827054a7eb12b2c59dbc71b9d5a2eccbe355e"
    ]
  },
  {
    "target": "typescript-docs",
    "commit": "30d41510e29d9c6537a92f1abcfd41689b61d27c",
    "topic": "01 絞り込み・API・画面テスト",
    "whole_file": false,
    "files": [
      "aea6129b3351bd35a18ec4a137b393c78fe0c5da6a7d319c83788f6e9628ac2d",
      "4956fd0b95af0d12ee4145e0c573381e0e88e5e467cfa5de3192d9de1b0019e0"
    ]
  },
  {
    "target": "typescript-docs",
    "commit": "2b226cfc7b1470ab023aacfa6b141fd00ddffe07",
    "topic": "01 絞り込み・API・画面テスト",
    "whole_file": false,
    "files": [
      "aea6129b3351bd35a18ec4a137b393c78fe0c5da6a7d319c83788f6e9628ac2d",
      "4956fd0b95af0d12ee4145e0c573381e0e88e5e467cfa5de3192d9de1b0019e0"
    ]
  }
]
-->
