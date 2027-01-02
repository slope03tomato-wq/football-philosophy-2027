---
title: レーダーチャートは百分位の分母を先に決めて作る
layer: 3
category: analysis
tags: [radar-chart, percentile, peer-group, per-90]
status: draft
country: International
language: en
source_type: 理論メディア
---

# レーダーチャートは百分位の分母を先に決めて作る

## 原則

百分位レーダーの各軸は「決めた集団の中で何%の選手より上か」であり、100点満点の採点ではない。形の大きさより先に、比較集団（ポジション・大会・期間・最低出場時間）という分母を決めて図に明記する。

## 判断基準

- 分母の4点（ポジション、大会、期間、最低出場時間）を図内に書く。書けないレーダーは証拠でなく挿絵として扱う
- 軸の値はper90など出場時間でならしてから百分位化する。総数のまま比べると出場時間の差が形になる
- 少ないほど良い指標（被奪取、ファウル等）は反転したかどうかを明記する。反転の有無で長い軸の意味が逆になる
- 実数値を併記する。百分位は距離を消すため、90と99の実数差は大きく、40と60の差はほぼゼロということが起きる
- 面積で比べない。軸の並び順を変えるだけで多角形の面積は変わる。軸ごとに読む

## 実際のプレー例

- 計算例: 540分で3得点の選手は0.50得点/90、2,700分で12得点の選手は0.40得点/90で、前者の軸が外へ出る。最低出場時間を900分に上げると前者は集団から外れ、以下の全員の順位が繰り上がる
- 計算例: 全軸40のレーダーと全軸80のレーダーでは、各軸は2倍でも面積は4倍になる。軸の値80・80・20・20を80・20・80・20に並べ替えるだけでも面積は変わる

## 指標の限界

百分位は集団の中の順位であり、集団が強ければ50でも高水準、弱ければ90でも通用しない。ポジションをまたいだ比較（SBとFW等）は問いが違うため並べない。守備指標はチームの保持率で機会自体が変わるため、調整の有無で形が変わる。提供元ごとに分母と定義が違うので、別サイトのレーダーを重ねない。

## 関連ノート

- batch7/analysis/c-08-visualisation-misreading-axes-colour-denominator.md（図全般の誤読防止）
- batch4/analysis/c-03-player-evaluation-context-adjustment-per90.md（per90の文脈調整と生数値の併記）
- batch4/analysis/c-04-recruitment-data-shortlist-funnel.md（候補絞り込みでの使い方）

## 参照

- International／英語、Tifolab「How to Read a Football Radar Chart, Step by Step」（分母の4点、出場時間の計算例、面積の罠）、https://www.tifolab.com/blog/how-to-read-football-radar-chart 、取得日 2027-01-02。出典の別: 理論メディア
- International／英語、Gegen Pres「What is a percentile in football stats?」（百分位と%の違い、比較集団の決め方）、https://gegensports.com/en/what-is-a-percentile-in-football-stats/ 、取得日 2027-01-02。出典の別: 理論メディア
