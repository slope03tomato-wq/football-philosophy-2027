---
title: 放送映像トラッキングは欠損の偏りを前提に使う
layer: 3
category: analysis
tags: [broadcast-tracking, missing-data, data-quality]
status: draft
country: Germany
language: en
source_type: 査読論文要旨
---

# 放送映像トラッキングは欠損の偏りを前提に使う

## 原則

放送映像から作るトラッキングは、画面外の選手を原理的に観測できない。スカウティングフィードでは選手活動の97%が見える一方、放送テレビ映像では50%未満しか見えない。欠損はランダムでなくボールから遠い選手に偏るため、総走行距離や高速走行距離のような身体指標は大きく歪み、フォーメーション認識のような戦術指標は比較的保たれる。

## 判断基準

- 身体負荷の評価に放送トラッキングを使う場合は、欠損補間の方法と可視率の開示を必須とする
- 戦術形状の判定は放送映像でも使える場面があるが、テレビ映像では精度低下を見込む
- 欠損区間を直線補間した軌跡は実測でないと明示し、速度・加速度のピークをそのまま読まない
- 指標ごとに「欠損に強いか弱いか」を分けてから採用を決める

## 実際のプレー例

- 公式トラッキングを正解として比較した実験では、可視性が身体強度の評価に有意に影響した一方、スカウティングフィードのフォーメーション認識には意味のある影響がなかった
- テレビ映像ではフォーメーション認識にも軽微な精度低下が出た

## 関連ノート

- batch4/analysis-b/01-pitch-control-time-to-intercept.md（全選手位置を前提とするモデル。欠損時の注意が本ノート）
- batch4/analysis-b/03-off-ball-run-detection-classification.md（画面内条件を持つ検出定義）

## 参照

- ドイツ／英語、Bassek et al.「Broadcast analytics - an evaluation of video-based tracking systems with constrained player visibility」Science and Medicine in Football 2025、https://pubmed.ncbi.nlm.nih.gov/40671171/、取得日 2027-01-02。出典の別: 査読論文要旨
