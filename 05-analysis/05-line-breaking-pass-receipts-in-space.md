---
title: ライン間受けは突破パスと受け手の空き距離で検出する
layer: 3
category: analysis
tags: [line-breaking, freeze-frame, reception]
status: draft
country: England
language: en
source_type: データ提供者文書
---

# ライン間受けは突破パスと受け手の空き距離で検出する

## 原則

ラインを破るパスは、映像の印象でなくフリーズフレームの選手位置から幾何学的に検出できる。StatsBomb 360の定義は、成功パスが相手ゴールへ少なくとも10%近づき、近接した守備者ペアの間を通るか守備ラインの裏へ入るもの。あわせて受け手から最寄り守備者までの距離帯（0–2、2–5、5–10、10ヤード超）で「スペースでの受け」を数えると、突破と受けの自由度を分けて評価できる。

## 判断基準

- 前進距離が長くても守備ラインの前を横切るだけのパスはライン突破に数えない
- 突破したかと、受け手が自由かは別指標にする。突破しても密着されていれば次へつながりにくい
- 可視選手数や可視エリア端までの距離を確認し、画面外選手が多いフレームの判定を割り引く
- チームの守備方針（ボックスを守るかZone 14へ出るか）で数値の意味が変わるため、方針とセットで読む

## 実際のプレー例

- 2022/23序盤のプレミアリーグではTrent Alexander-ArnoldとJoão Canceloがライン突破パスの上位で、SB／WBが前進の担い手だった
- PedriはZone 14での受けの62%が5ヤード以上の空きを伴い、Leroy Sanéの32%と対照的だった
- アーセナルはZone 14へのパスを1試合7.1本に抑え73%で5ヤード以内に守備者がいた一方、トッテナムは20.9本・50%だったが、両者とも守備指標は上位で方針の違いを反映する

## 関連ノート

- batch3/situation-a/21-between-lines-number-ten-positioning.md（ライン間ポジショニング自体。本ノートは検出定義）
- batch4/analysis-b/03-off-ball-run-detection-classification.md（受け手の動きの分類）

## 参照

- イングランド／英語、Hudl StatsBomb「Launch New 360 Metrics: Line-Breaking Passes and Ball Receipts In Space」、https://blogarchive.statsbomb.com/articles/soccer/statsbomb-launch-new-360-metrics-line-breaking-passes-and-ball-receipts-in-space-2/、取得日 2027-01-02。出典の別: データ提供者文書
