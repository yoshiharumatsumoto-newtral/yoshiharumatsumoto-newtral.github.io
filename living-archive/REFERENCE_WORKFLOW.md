# LIVING ARCHIVE｜継続改善の手順

NEWTRAL. REFERENCES は独立の研究ライブラリ。公開ポートフォリオには原簿・非公開情報を複製せず、採用済みの技法だけを reference-adoptions.json に記録する。収集が停止中でも既存の許諾確認済み技法から改善できる。

## 一回の改善ループ

1. 現行 main の index.html、public-data.json、reference-adoptions.json を読み、公開ページの現状と課題を確認。
2. NEWTRAL. REFERENCESを読み取り専用で参照。非表示・除外は使用しない。既採用と重複しない技法を最大1件選択。原本コード・作者・ライセンス・利用範囲を再確認。画像・音・フォントの権利はコードと区別。
3. 独自のUIと許諾済み作品で小さく実装。無操作でも見られ、操作でき、読みやすいこと。動き軽減設定、スマホ、キーボード、停止、負荷、既存10作品とReferences直接リンク2か所を壊さない。
4. 構文テストとブラウザ実画面・操作テストを実施。失敗や未確認の重大項目があるときは本番を更新せず理由・次の手順をNotionに記録。良い候補がない場合は無理に変更しない。
5. 採用時は技法の出典・許諾・発想・実装箇所・日付をreference-adoptions.jsonへ追記し、コードと一緒にGitに記録。mainの再取得・公開ページの実表示確認を行い、コミットSHA・変更前後・試験・残課題をNotionへ。公開範囲、非公開原本、外部API認証情報は絶対に公開しない。

## 公開データ

public-data.json は既存の schema_version 1 を保持。各画像は本物の作品から取得した公開可能素材に限る。画像不明時は「画像未登録」と表示し、代替のイメージ生成は行わない。新規公開許諾は本人の意思を確認。原本写真・クライアントの素材の再掲載は別途許諾を確認する。

## サムネイルの由来（2026-12-30）

- tile-wave: 波紋が動作中の実画面。https://tile-wave-newtral.spry-clove-0963.chatgpt.site/
- parallax: 公開作品の中央ロゴ部分。クライアントの住宅写真は転載しない。https://parallax-sunpro.netlify.app/
- sculpture-of-sound: 作品の実際の開始画面。https://sculpture-of-sound.netlify.app/
- sound-engine: 実際の操作パネルのキャプチャ。https://yoshiharumatsumoto-newtral.github.io/NWTRLsoundengine/
- cawasu: 公開プロトタイプのホーム画面。https://cawasu.pages.dev/

## 対象URL
- portfolio: https://yoshiharumatsumoto-newtral.github.io/living-archive/
- reference: https://newtral-references.spry-clove-0963.chatgpt.site/

原本の自動収集や権限はこのワークフローで変更しない。追加課金・有料API・有料素材は使用しない。
