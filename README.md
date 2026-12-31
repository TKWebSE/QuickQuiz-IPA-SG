# QuickQuiz-IPA-SG | 情報セキュリティマネジメント試験（SG）

<img src="mascot/hoshiguga/assets/icon.png" width="88" alt="情報セキュリティマネジメント試験（SG） のアプリアイコン">

**1アプリにつき1資格**。Quick Quizの共通雛形から派生した、分野別・苦手問題の反復学習用オフラインクイズです。

## 概要と教材範囲

2026-12-30確認。初期問題集であり、全範囲網羅・合格保証・公式アプリを意味しない。 2024・2025・2026年度の実出題公開過去問28問＋独自事例問題2問。科目Bの本番長文・多肢形式は未収録。

初期収録：**30問**（20分野）。区分：ipa-public-past: 28問, original-practice: 2問。公開過去問は再利用条件を確認したものだけ収録し、他は独自類題。公式教材ではなく、全試験範囲の網羅・合格を保証しません。解説・出典を表示します。

**レビュー状況**：初期教材の技術検証版。Claudeによる正解を伏せた独立解答・根拠・問題品質レビューは未完了です。実際の試験の前には主催者の最新情報を確認してください。

| 分野 | 問数 |
| --- | ---: |
| リスク管理 | 2 |
| インシデント対応 | 1 |
| ネットワーク | 4 |
| 認証 | 2 |
| 脆弱性管理 | 2 |
| 法令・ガイドライン | 3 |
| 監査 | 1 |
| サービス管理 | 1 |
| セキュリティ監視 | 1 |
| セキュリティ対策 | 1 |
| 人的・組織的対策 | 1 |
| システム管理 | 2 |
| データ管理 | 1 |
| 情報資産管理 | 1 |
| マルウェア対策 | 1 |
| 暗号・PKI | 1 |
| 内部統制 | 1 |
| 業務改善 | 1 |
| 品質管理 | 1 |
| 科目B・事例練習 | 2 |

## 実際の画面（この資格版の起動確認）

ホームの資格名、ブラウザのタブ、ホーム画面追加用の画像、Android の標準ランチャーアイコンに同じ PNG を使用します。Android は次のビルドで反映されます。

| PCホーム | スマートフォンホーム |
| --- | --- |
| ![情報セキュリティマネジメント試験（SG） のPCホーム](docs/screens-current/home-1280.png) | ![情報セキュリティマネジメント試験（SG） のスマートフォンホーム](docs/screens-current/home-360.png) |

| スマートフォン問題 | 解説 | 成績 |
| --- | --- | --- |
| ![問題](docs/screens-current/question-360.png) | ![解説](docs/screens-current/feedback-360.png) | ![成績](docs/screens-current/result-360.png) |

## 利用方法

- PC：リポジトリを取得し index.html をブラウザで開く。通信・ログイン不要。
- Android：独立アプリID jp.tkwebse.quickquiz.ipa_sg。既存Quick Quizとは別の端末保存領域。 [ビルド手順](android/README.md)。Android実機・iOS・正式署名配布は未確認。
- 分野別演習、四択、正誤、解説、成績表、苦手問題の再演習。成績は端末保存、共有・同期なし。
- 問題ファイルは quiz.js。改訂時に別問題に同じIDを再利用しない。

## 利用条件・出典

IPA公開過去問は、教育用途・試験制度の趣旨に沿う場合は原則として許諾や使用料不要。著作権放棄ではない。第三者の著作物が含まれる場合は別途権利確認。年度・期・試験名・科目・問番号を表示し、レイアウト変更を表示する。アプリのOSSライセンスはIPA問題本文には適用しない。

収録したIPAの公開過去問の著作権はIPA等に帰属します。教育目的での再利用条件は [IPA公式FAQ](https://www.ipa.go.jp/shiken/faq.html) を参照。出典・年度・問題番号と表示用の変更を各問に明記。IPA問題本文・選択肢は本リポジトリのプログラムに対するライセンスの対象外です。独自の解説と区別します。

- https://www.ipa.go.jp/shiken/kubun/sg.html
- https://www.ipa.go.jp/shiken/kubun/sg/outline.html
- https://www.ipa.go.jp/shiken/syllabus/gaiyou.html
- https://www.ipa.go.jp/shiken/syllabus/henkou/2026/20261222.html
- https://www.ipa.go.jp/shiken/faq.html
- https://www.ipa.go.jp/shiken/mondai-kaiotu/sg_fe/koukai/2024r06.html
- https://www.ipa.go.jp/shiken/mondai-kaiotu/sg_fe/koukai/2025r07.html
- https://www.ipa.go.jp/shiken/mondai-kaiotu/sg_fe/koukai/2026r08.html
- https://www.ipa.go.jp/shiken/mondai-kaiotu/sg_fe/koukai/eid2eo0000007g1d-att/2024r06_sg_ans.pdf
- https://www.ipa.go.jp/shiken/mondai-kaiotu/sg_fe/koukai/eid2eo0000007g1d-att/2024r06_sg_qs.pdf
- https://www.ipa.go.jp/shiken/mondai-kaiotu/sg_fe/koukai/rcu1hd0000012qj6-att/2026r08_sg_ans.pdf
- https://www.ipa.go.jp/shiken/mondai-kaiotu/sg_fe/koukai/rcu1hd0000012qj6-att/2026r08_sg_qs.pdf
- https://www.ipa.go.jp/shiken/mondai-kaiotu/sg_fe/koukai/tbl5kb0000005r9r-att/2025r07_sg_ans.pdf
- https://www.ipa.go.jp/shiken/mondai-kaiotu/sg_fe/koukai/tbl5kb0000005r9r-att/2025r07_sg_qs.pdf

## 技術検証

JavaScript構文とオフラインPlaywrightで、PC幅は全収録問題、スマートフォン幅は分野別演習・採点・苦手復習・履歴・表示を確認。README画像はこの資格版の実画面。GitHub Actionsで再実行。元の [Quick Quiz](https://github.com/TKWebSE/quick-quiz) main 27584d71ff22581f94a8795b775be3ddb627035c から独立コピー。親アプリの成績、私的データ、鍵、Git履歴はコピーしていません。旧雛形の参考画像は本資格版の現行画面ではありません。
