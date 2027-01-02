---
title: 年齢曲線はポジション別・生存バイアス込みでピークを読む
layer: 3
category: analysis
tags: [age-curve, peak-age, survivorship-bias]
status: draft
country: England
language: en
source_type: 理論メディア
---

# 年齢曲線はポジション別・生存バイアス込みでピークを読む

## 原則
ピーク年齢は1つの数字ではなく、ポジションと測る能力（速度依存か判断依存か）でずれる分布である。横断平均（その年齢で残っている選手の平均）は、弱い選手が先に消える生存バイアスで高齢帯が不自然に高く出るため、同一選手を追う縦断推定と分けて読む。

## 判断基準
- 前線・ウイングなど速度依存の役割は20代半ば、CB・GKなど位置取りと判断の比重が高い役割はそれより後、と幅で置く
- 33歳以上の帯が若年帯より高い曲線を見たら、加齢の効果でなく残存者の選別をまず疑う
- 契約年数を決めるときは平均ピークでなく、その選手個人の直近の走行・出場率の傾きを優先する
- 出場機会（先発割合）のピークと、パフォーマンス指標のピークは別物として区別する
- 若手の伸びを予測するときは、曲線の平均上昇分をそのまま個人に足さない（伸びる者と消える者の混合平均である）

## 実際のプレー例
- xG+xA per90で描いた年齢帯別表では、FWは16-20歳0.434から27-29歳0.497へ上がり、33-45歳帯で0.540と最高になるが、出典自身がこれは生存者の帯だと警告する。DFだけは27-29歳0.124を頂点に30歳以降下がる
- 5大リーグの先発データ（304,654先発）では先発機会のピークはCF24歳、ウイング・SB・CM・CB25歳、GK28歳で、30歳以上の先発割合はGK42%に対しウイング14%だった。機会の曲線と能力の曲線がずれる好例である
- WhoScored評価を用いたDendir（2016）はFW約25歳、DF約27歳のピークを示し、順序（前が早く後ろが遅い）は手法を変えても概ね保たれる

## 指標の限界
評価点ベースの曲線は評価モデルの癖を引き継ぐ。リーグ水準の変化、戦術の時代変化、負傷歴は年齢と混ざる。個人のピークのばらつきは平均曲線よりはるかに大きく、平均は集団の記述であって個人の予言ではない。

## 関連ノート
- batch7/analysis/b-07-youth-breakout-survivorship-bias.md（若手側の生存バイアス）
- batch4/analysis/c-03-player-evaluation-context-adjustment-per90.md（per90の文脈調整）

## 参照
- England／英語、xG Lab「Ageing curves: at what age does a player peak, in numbers?」、https://xglabfootball.com/en/articles/data-aging-curves/ 、取得日 2027-01-02。出典の別: 理論メディア
- Sweden／英語、Linköping University「Age of Peak Performance among Soccer Players in Sweden」、https://www.ida.liu.se/~patla00/publications/ISACE24-preprint.pdf 、取得日 2027-01-02。出典の別: 学術論文
