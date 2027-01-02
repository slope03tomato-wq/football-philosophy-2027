---
title: オフボールランは閾値と10分類で検出する
layer: 3
category: analysis
tags: [off-ball-run, detection, classification]
status: draft
country: France
language: en
source_type: データ提供者文書
---

# オフボールランは閾値と10分類で検出する

## 原則

オフボールランを数えるには、まず検出条件を固定する必要がある。SkillCornerの定義では、0.7秒以上・4.2m/s（15km/h）超で、パス選択肢であるかラン中／直後にパスを受けた動きだけをランとし、画面内に少なくとも一瞬映っていることを要する。そのうえでLSTMで10種（dropping off、coming short、pulling wide、pulling half space、support、run ahead of the ball、overlap、underlap、in behind、cross receiver）に分類する。

## 判断基準

- 閾値未満の短い位置調整はランに数えないため、ゆっくりしたライン間受けは別指標で見る
- パス選択肢でない走りは除外されるので、囮だけの走りは過小に数えられると理解する
- in behindは最終ライン裏を攻めるもの、run ahead of the ballは保持者より前だが最終ラインを越えないものとして区別する
- cross receiverはクロスが実際に来なくても、来うる状況でボックスへ入るランを含む

## 実際のプレー例

- 中央からワイドチャネルへ出て保持者より外側で終わる動きはpulling wide、中央からハーフスペースで終わる動きはpulling half spaceと分類される
- 保持者の後方から前方へ抜け、受け手が保持者より内側ならunderlap、外側ならoverlapになる

## 関連ノート

- batch1/individual/channel-run-between-centre-back-full-back.md（チャネルラン自体の戦術。本ノートは検出・分類の定義）
- batch4/analysis-b/02-space-creation-counterfactual-removal.md（分類でなく価値で測る方法）

## 参照

- フランス／英語、SkillCorner「Off-ball run and run types」、https://skillcorner.crunch.help/en/getting-started/run-detection-and-classification、取得日 2027-01-02。出典の別: データ提供者文書
