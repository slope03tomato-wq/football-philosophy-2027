---
title: 監督交代効果は「替えなかった同条件チーム」と比べて初めて測れる
layer: 3
category: analysis
tags: [manager-change, regression-to-mean, matching]
status: draft
country: International
language: en
source_type: 学術論文
---

# 監督交代効果は「替えなかった同条件チーム」と比べて初めて測れる

## 原則

監督は成績の底で解任されるため、交代後の改善の大半は平均への回帰である。効果は交代前後の差ではなく、同じ不振軌道にありながら替えなかったチームとの差で測り、相手強度とホーム／アウェイの日程を調整してから読む。

## 判断基準

- 比較群は「直近5試合の勝点軌道が同じで、監督を替えなかったチーム」から作る。交代チームの回復から比較群の回復を引いた残りが効果の候補である
- 結果（勝点）と内容（xG由来の期待勝点）を分ける。勝点だけが崩れて内容が安定している不振は、運の振れであり、誰が指揮しても回復しやすい
- 日程調整を入れる: 交代直後の相手が格下・ホーム連戦なら回復は日程の産物でありうる。相手強度と会場を調整した期待値との差で評価する
- 窓の長さを事前に決める（例: 交代後10試合）。窓を結果を見て選ぶと、都合のよい区間だけを拾うチェリーピッキングになる
- 平均効果と個別のばらつきを分けて報告する。平均がゼロ近くても、成功例と失敗例の幅が大きければ「誰に替えるか」が本当の意思決定である

## 実際のプレー例

- 欧州5か国の1・2部（男子）でシーズン中の監督交代331件を、直近5試合の軌道が同一で替えなかったチームとマッチングした研究では、解任前に勝点は1試合あたり1.28から0.34へ崩れたが、期待勝点は1.26〜1.38で安定していた。交代後10試合の効果推定は勝点で−0.18〜+0.13、期待勝点で−0.06〜+0.05と、いずれも信頼区間がゼロを含み、検出可能な改善はなかった
- ベルギーの1〜3部8,392試合を扱った初期の研究でも、交代後4試合の改善は、同程度に落ち込みながら替えなかった対照群にも同様に起きており、著者らは平均への回帰で説明でき、新監督の効果とは帰属できないとした

## 指標の限界

マッチングは観測できた軌道しかそろえられない。ロッカールームの亀裂や主力の復帰予定のように、クラブだけが知る情報で解任が決まる場合、比較群との差にその情報の効果が混ざる。また平均効果が小さいことは、特定の交代（戦術のミスマッチ解消等）が無効という意味ではない。

## 関連ノート

- batch4/analysis/b-10-sample-size-shrinkage-regression.md（平均への回帰と縮小）
- batch4/analysis/c-08-rest-home-away-adjustment-confounding.md（日程・会場の調整）
- batch7/analysis/d-01-correlation-causation-confounding-selection-bias.md（交絡と選択の見分け方）

## 参照

- 国際／英語、「The sacking illusion: A counterfactual analysis of mid-season coaching changes using points and expected points in European football」、https://www.tandfonline.com/doi/abs/10.1080/02640414.2026.2698238 、取得日 2027-01-02。出典の別: 学術論文
- ベルギー／英語、Balduck & Buelens「Does sacking the coach help or hinder the team in the short term? Evidence from Belgian soccer」、https://ideas.repec.org/p/rug/rugwps/07-430.html 、取得日 2027-01-02。出典の別: 学術論文
