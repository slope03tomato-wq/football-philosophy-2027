---
title: 可視化は軸・色・分母を図の中に残して誤読を防ぐ
layer: 3
category: analysis
tags: [visualisation, axes, colour, denominator]
status: draft
country: International
language: en
source_type: 理論メディア
---

# 可視化は軸・色・分母を図の中に残して誤読を防ぐ

## 原則

正確な数字でも、軸の切り取り、色だけの区別、分母の省略で図は嘘をつく。大会・ポジション・期間・最低出場時間・単位は、図の外の説明文でなく図の中に残す。切り取られて転載されても意味が保たれる形にする。

## 判断基準

- 棒グラフはゼロから始める。長さで比べる図の軸を切ると差が何倍にも見える。小さい差を見せたいときはドットプロットに替える
- 折れ線の軸拡大は許容されるが、範囲を副題に明記する。2軸グラフは単位の違う2量の相関を捏造しやすいので、上下2段の図に分ける
- 色だけに意味を持たせない。直接ラベル、形、線種を併用し、赤緑の対比は色覚の違いで読めない人がいる前提で避ける
- 分母と母集団を図内に書く。百分位・ランキング・「トップ」は、対象リーグ、ポジション、最低出場時間なしでは意味が定まらない
- 総数・per90・割合・貢献シェアを同じ図に混ぜない。単位が違う行は分けるか、各行に単位を付ける
- 書き出し後に実寸で確認する。縮小で消える注記は、最初から図の主要部へ移す

## 実際のプレー例

- 軸の例: 72%と68%の成功率を66%から始まる棒で描くと、一方が3倍強く見える。ゼロ基線に戻せば近い差として読める
- 分母の例: ある選手のチーム貢献プロフィールでは、行ごとに本数・割合・派生レートが混ざり、棒は百分位、数字は貢献値を表していた。すべての%が同じ分母だと思って読むと、整った図から誤った物語が作れる

## 指標の限界

図の点検は計算の正しさを保証しない。分母の取り方や母集団の選び方自体が不適切なら、誠実な軸でも結論は歪む。また図は記述であり予測ではない。「この図が示す範囲」を超えた見出しを付けないことが最後の防衛になる。

## 関連ノート

- batch7/analysis/c-09-radar-chart-percentile-denominator.md（レーダー固有の誤読）
- batch4/analysis/c-03-player-evaluation-context-adjustment-per90.md（per90と文脈調整）
- batch4/analysis/b-10-sample-size-shrinkage-regression.md（小標本の扱い）

## 参照

- International／英語、FBPlot「Common Football Data Visualization Mistakes」（母集団・単位・色・切り取りの点検12項目と分母混在の実例）、https://fbplot.com/blog/football-data-visualization-mistakes 、取得日 2027-01-02。出典の別: 理論メディア
- International／英語、Zelm Kettlebounce「Spot Misleading Sports Charts」（棒のゼロ基線、2軸、色覚への配慮）、https://zelmkettlebounce.living/honest-charts.html 、取得日 2027-01-02。出典の別: 理論メディア
