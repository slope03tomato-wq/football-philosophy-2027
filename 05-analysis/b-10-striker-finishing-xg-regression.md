---
title: ストライカーのxG超過は大半が回帰し決定力は遅れて現れる
layer: 3
category: analysis
tags: [finishing, xg-overperformance, regression]
status: draft
country: England
language: en
source_type: 理論メディア
---

# ストライカーのxG超過は大半が回帰し決定力は遅れて現れる

## 原則
得点−xGの超過は、決定力という技能と偶然の混合物で、1季の標本（80〜120本）では偶然の方が大きい。超過の大半は翌季に平均へ戻るが、これは「借りを返す」のではなく、新しいシュートが平均並みに決まるだけである。持続する超過は数百本単位でしか判別できない。

## 判断基準
- 1季+5の超過は、真の決定力として1前後だけを織り込み、残りは回帰前提で次季を予測する
- 評価の主軸は超過でなく、好機に入る量（npxG per90とシュート数）に置く。こちらは季をまたいで安定する
- PKは分けて数える。PKのxGは全員同じ値で、決定力の議論を汚す
- 超過を技能と主張するときは、最低でも300本超の累積と、配置（PSxG−xG）の裏付けを要求する
- 回帰は「次は下振れる」予言ではない。過去の超過は確定した得点であり、将来が平均並みに戻るだけである

## 実際のプレー例
- 6リーグ62万本の非PKシュート分析では、100本あたり偶然のばらつきは約±2.7得点、技能の個人差は約±1.3得点で、両者が釣り合うのは約425本だった。1季の決定力は信号15〜20%程度である
- 得点/xG比で上位10%だった選手群（1.60倍）は翌季1.03倍へ、下位10%（0.56倍）は0.95倍へ戻った。+5以上超過した81季の翌季平均超過は+0.8得点にとどまる
- 通算300本超の404人では、偶然だけなら約5%が95%範囲の外に出るはずが実際は13%で、技能は存在する。ソン・メッシ・ケイン等が長期超過側に残り、ハーランドとサラーはほぼxG通りに決めて、量で稼ぐ型である

## 指標の限界
xGモデルが見ない要素（GK位置、DFの寄せ、利き足の角度）を上手く使う選手は、モデル基準では「超過」として現れ続けるため、超過の全部を偶然と切るのも誤りである。役割・チーム変更は季またぎの持続を弱める。300本打てる選手自体が生存者であり、脱落した下手な決定力は標本に残らない。

## 関連ノート
- batch4/analysis/a-01-xg-calibration-and-limits.md（xG自体の較正）
- batch4/analysis/b-10-sample-size-shrinkage-regression.md（回帰と縮小の一般論）
- batch7/analysis/b-09-goalkeeper-psxg-save-percentage-denominator.md（配置を見るPSxG）

## 参照
- England／英語、QuantFPL「Do xG overperformers keep overperforming?」、https://quantfpl.com/blog/xg-overperformance-finishing 、取得日 2027-01-02。出典の別: 理論メディア
- England／英語、xGoalsPro「Finishing skill: do players keep beating their xG?」、https://xgoalspro.com/xg/finishing-skill/ 、取得日 2027-01-02。出典の別: 理論メディア
