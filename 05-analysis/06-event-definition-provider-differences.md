---
title: イベント定義は提供者ごとに違い、意図でなく観察可能な条件で書く
layer: 3
category: analysis
tags: [event-data, definitions, provider]
status: draft
country: International
language: en
source_type: 実務ガイド
---

# イベント定義は提供者ごとに違い、意図でなく観察可能な条件で書く

## 原則

パス、キャリー、デュエル、プレッシャーは競技規則に定義がないため、提供者ごとに意味が違う。Optaのキャリーは5m以上、StatsBombは最低距離なしで静止も含む。Optaのパス統計はクロスを含まず、StatsBombはクロスをフラグ付きパスとして含む。同じ名前の数値を出典をまたいで比べると、定義差を選手差と誤読する。

## 判断基準

- 自前で定義する場合は、定義文・観察可能な判定条件・含む／含まない・境界事例・タイムスタンプ規則の6項目を書く
- 「意図した」「狙った」は見えないため、ボールの進路や味方の動きなど見える証拠に置き換える
- プレッシャーは距離・接近の有無・開始／終了・どのイベントに圧フラグが継承されるかを決める。公開定義には距離閾値がない
- 失敗タックルを記録するか、デュエルを1件か2件の連携記録にするかを先に決める

## 実際のプレー例

- 3m運んでパスした場面はStatsBomb式ではキャリー、Opta式ではキャリーでない。モデルを一方で学習し他方で評価すると壊れて見える
- 慌てたクリアが偶然味方に届いた場面は、接触時点の観察条件でクリアのままにするなど、境界事例を事前に裁定しておく

## 関連ノート

- batch4/analysis-b/07-video-tagging-taxonomy-qa.md（タグ付け運用と一致率。本ノートは定義そのものの差）
- batch4/analysis-b/04-ppda-pressing-intensity-limits.md（定義差が比較を壊す実例）

## 参照

- 国際／英語、Train Matricx「Football Event Definitions: Where Taggers Disagree」、https://trainmatricx.com/blog/football-event-definitions-pass-duel-pressure-tagging、取得日 2027-01-02。出典の別: 実務ガイド
