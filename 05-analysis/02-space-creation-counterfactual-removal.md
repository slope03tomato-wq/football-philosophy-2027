---
title: スペース創出は選手を消した反事実との差で測る
layer: 3
category: analysis
tags: [space-creation, counterfactual, off-ball]
status: draft
country: International
language: en
source_type: 研究・実装文書
---

# スペース創出は選手を消した反事実との差で測る

## 原則

ボールに触れない選手の貢献は、その選手がいる場合といない場合のピッチコントロール面の差で測れる。各フレームで全員いる基準面を作り、対象選手1人を除いて再計算し、期待ポゼッション価値（EPV）で重み付けした差をその選手のスペース創出とする。ペナルティエリア内の空間は自陣ゴールライン上の空間より重く数える。

## 判断基準

- 創出量は面積そのものでなく、EPVで重み付けした価値ある空間の増分で比べる
- 1人だけを消す反事実は、守備の再編成をモデル化しないため、複数守備者を引きつける選手を過小評価しうると明記する
- ボール位置を固定する前提では、保持者の選択肢の変化は捉えられない
- トラッキングのない試合では算出できず、イベントデータだけで代用しない

## 実際のプレー例

- Fernández & Bornn（2018）の枠組みを実装した事例では、フレームごとに選手を1人ずつ除いて再計算し、試合全体へ集計してオフボール貢献を順位付けする
- デコイランで守備者を引っ張り、味方の受ける空間が広がる場面は、ランした本人が触らなくても創出として記録される

## 関連ノート

- batch4/analysis-b/01-pitch-control-time-to-intercept.md（基礎となる支配面）
- 02-principles/off-ball/movement.md（オフボールの動き一般。本ノートはその定量化手法）

## 参照

- 国際／英語、Hugging Face「Space Creation — Per-Player Counterfactual Space-Creation Value」（Fernández & Bornn 2018に基づく実装）、https://huggingface.co/luxury-lakehouse/space-creation-method、取得日 2027-01-02。出典の別: 研究・実装文書
