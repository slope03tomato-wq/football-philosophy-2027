---
title: GK評価はセーブ%の分母とPSxGの差で読む
layer: 3
category: analysis
tags: [goalkeeper, psxg, save-percentage]
status: draft
country: England
language: en
source_type: 理論メディア
---

# GK評価はセーブ%の分母とPSxGの差で読む

## 原則
セーブ%は「枠内シュートのうち止めた割合」で、シュートの難しさを一切含まない。遠距離の緩いシュートばかり受けるGKは高く、至近距離の決定機ばかり受けるGKは低く出る。PSxG（シュート後の到達位置まで見た得点確率）の合計から実失点を引いた差が、受けたシュートの難しさを織り込んだ阻止量になる。

## 判断基準
- セーブ%を比べるときは分母（枠内シュート数、PK除外か）を確認し、分母の小さい%は順位に使わない
- PSxG−失点は累計量なので、出場時間で割るか枠内シュート数で割ってから比べる。分母の選び方で順位が変わることを添える
- 提供元でPSxGの定義が違う（到達位置のみか、球速・軌道まで含むか）ため、異なる提供元の数字を引かない
- オウンゴールとPKの扱い（除外が通例）をそろえてから比べる
- シュート阻止以外の仕事（クロス対応、配球、飛び出し）はPSxG差に入らないため、別指標で並べる

## 実際のプレー例
- 2019-20プレミアでヘンダーソンとデ・ヘアはともにクリーンシート13・失点32（PK・OG除く）、受けたシュート数も126対128でセーブ%はほぼ同じだったが、受けたxGOT（枠内到達位置込み）は39.4対33.0と差があり、同じ失点でも前者の方が難しいシュート群を止めていた
- スタリッジの2018年のロングシュートは打つ前xG0.03が、隅への到達でxGOT0.58に跳ねた。打つ前のxGでGKを評価すると、この失点はGKの失態のように見えてしまう
- PSxG合計1.70の4本で1失点なら差は+0.70。0.80のシュートを入れられても差は−0.20で、0.10を入れられると−0.90になる。難しさで重みが変わるのが要点である

## 指標の限界
PSxGは「平均的GKなら入る確率」であり、GKの立ち位置がシューターの狙いを変えた効果は測れない。枠外シュートは0扱いのため、角度を消して枠外へ追いやる上手さは数に入らない。1季の枠内シュートは100本前後で、差の数ゴールは偶然の範囲と重なる。

## 関連ノート
- batch4/analysis/a-01-xg-calibration-and-limits.md（打つ前xGの較正。本ノートは打った後）
- 05-analysis/goalkeeper-one-on-one.md（1対1局面の読み）

## 参照
- England／英語、Hermes Stats「Football Goalkeeper Stats: Save Percentage, Post-Shot Expected Goals and Passing」、https://hermesstats.com/en/guides/football-goalkeeper-stats-psxg/ 、取得日 2027-01-02。出典の別: 理論メディア
- England／英語、HapSport「Goals Saved Above Expected: What the Goalkeeper Stat Measures」、https://hapsport.com/articles/goals-saved-above-expected 、取得日 2027-01-02。出典の別: 理論メディア
