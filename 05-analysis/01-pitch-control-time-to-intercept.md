---
title: ピッチコントロールは距離でなく到達時間で測る
layer: 3
category: analysis
tags: [pitch-control, tracking-data, space]
status: draft
country: England
language: en
source_type: 理論メディア
---

# ピッチコントロールは距離でなく到達時間で測る

## 原則

ピッチコントロールは、ある地点にボールが来たらどちらのチームが支配できるかの確率である。最寄り選手までの距離だけのボロノイ分割では不十分で、各選手の現在速度・最高速度・加速度から到達時間を求め、不確実性を入れて確率化する。さらに全地点を等価に数えず、ボール近傍の関連する空間と、相手守備裏のような価値の高い空間を重み付けして初めて判断材料になる。

## 判断基準

- 距離が近くても逆向きに走っている選手は、遠くても向き合って加速できる選手より到達が遅いと扱う
- 長いサイドチェンジではボールの飛行時間（例として約3秒）中に守備が戻るため、蹴る瞬間の支配率だけで受け手の自由を判断しない
- 自陣GK周辺など価値の低い空間の支配率が高いだけでは、攻撃の優位とは判定しない
- ライブ利用時はトラッキングの遅延（出典では約7分）と精度低下を前提にし、試合後の再処理データと混同しない

## 実際のプレー例

- リヴァプールのWilliam Spearmanのモデルでは、25fps・90分で約150万点のトラッキングから、選手ごとの到達時間とコントロール確率を算出する
- Andy RobertsonからTrent Alexander-Arnoldへの対角パスは、到着までに状況が変わるため、蹴る瞬間に空いていても受け手が自由とは限らないという例が示される

## 関連ノート

- 05-analysis/counter-press-measurement.md（プレス測定。本ノートは空間支配の確率化そのもの）
- batch4/analysis-b/02-space-creation-counterfactual-removal.md（選手を消す反事実で創出を測る応用）

## 参照

- イングランド／英語、Training Ground Guru「William Spearman: How Liverpool create pitch control models」、https://trainingground.guru/articles/william-spearman-how-liverpool-create-pitch-control、取得日 2027-01-02。出典の別: 理論メディア
