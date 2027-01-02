---
title: 小標本の極端な数値は基準へ縮小して読む
layer: 3
category: analysis
tags: [sample-size, shrinkage, regression-to-mean]
status: draft
country: International
language: en
source_type: 解説記事
---

# 小標本の極端な数値は基準へ縮小して読む

## 原則

観測値は真の能力と標本ノイズの和である。4試合で1試合2.5得点のチームをそのまま2.5と評価すると過信になるため、リーグ平均へ標本サイズに応じた強さで縮小（シュリンケージ）する。これは平均へ落ちる運命の話ではなく、極端さの一部がノイズだった分だけ次が穏やかになるという算術である。

## 判断基準

- 指標のノイズ量で必要な標本を変える。パス成功率やシュート数は安定が速く、得点や決定率は遅い。xGは得点より速いが小標本の万能薬ではない
- 点推定でなく範囲を併記する。例としてxG 1.6でも妥当範囲1.2–2.0なら判断の強さを変える
- 前半で見つけたパターンを後半など別標本で検証し、結果を見てから問いを変えない
- 標本が大きくても、対象大会・時期がずれていれば偏りは消えない。量と質を分けて点検する

## 実際のプレー例

- リーグ平均1.40、事前を6試合分とすると、4試合10得点（平均2.50）の縮小推定は1.84、20試合28得点（平均1.40）は1.40のままになる
- その後10試合で14得点を加えると14試合平均約1.71、縮小推定は約1.62へ動き、証拠が増えるほど観測値へ寄る

## 関連ノート

- 05-analysis/data-checks-intuition-disagreement-discovery.md（データと直感の照合。本ノートは標本と縮小）
- batch4/analysis-b/04-ppda-pressing-intensity-limits.md（1試合PPDAの読み過ぎ注意）

## 参照

- 国際／英語、「Sample Size in Football Analysis」、https://nation99.github.io/articles/sample-size-football-analysis.html、取得日 2027-01-02。出典の別: 解説記事
