---
title: Plus-MinusはRAPMの正則化で味方・相手と切り分ける
layer: 3
category: analysis
tags: [plus-minus, rapm, ridge-regression]
status: draft
country: England
language: en
source_type: 理論メディア
---

# Plus-MinusはRAPMの正則化で味方・相手と切り分ける

## 原則
素のPlus-Minus（出場中の得失点差）は強いチームの選手を自動的に高くする。RAPM（Regularized Adjusted Plus-Minus）は、同じメンバー構成が続く区間（スティント）ごとに、味方10人・相手11人を同時に回帰へ入れて個人の係数を分離し、リッジ罰則で係数を0方向へ縮める。目的変数は希少な得点より、xG差やVAEP差のような頻度の高い量が安定する。

## 判断基準
- ほぼ常に一緒に出る2人は分離できないときは、個別順位を断定せずペア合計として読む（多重共線性）
- 罰則の強さλは交差検証で選び、λを変えて順位が大きく動く選手は「推定が不安定」と明記する
- 出場分数が少ない選手ほど縮小が強く効く前提で、信頼区間が0をまたぐ係数は優劣の根拠にしない
- スコア状態・ホーム／アウェイ・退場者数・監督を統制していないモデルは、統制済みと同一表で比べない
- 攻撃RAPMと守備RAPMを別々に推定したときは、単純合計が総合RAPMと一致しなくても誤りとしない

## 実際のプレー例
- 強豪の控えDFが弱い相手戦だけに出て素のPlus-Minusが+15でも、相手と味方を統制すると係数がほぼ0に縮む、というのが典型的な補正である
- Macro-FootballのLeviathanは5大リーグ6季分の区間データで、味方・相手・監督・スコア・会場・人数を統制し、得点でなくxG率を目的変数にして攻撃／守備の孤立影響を出す。パス成功率のような「どうプレーしたか」ではなく「出ている間チームの好機創出・抑制がどう変わるか」だけを測る設計である

## 指標の限界
ボール外の貢献も含む反面、なぜ効くかは説明しない。交代が少なくメンバー構成の variation が乏しいリーグ／シーズンでは分離自体が弱い。正則化は分散を下げる代わりに真のスターも平均へ寄せる（バイアスと分散の交換）。目的変数にxGを使うと、xGモデルが拾わない好機（シュートに至らない崩し）は数に入らない。

## 関連ノート
- batch4/analysis/b-10-sample-size-shrinkage-regression.md（縮小推定の一般論。本ノートはメンバー分離への応用）
- batch4/analysis/a-04-vaep-action-value-scoring-conceding.md（目的変数に使う行動価値）

## 参照
- England／英語、Macro-Football「Leviathan Model 2.0 - Isolated Impact of Football Players」、https://macro-football.com/about/lev2.0/ 、取得日 2027-01-02。出典の別: 理論メディア
- Austria／英語、arXiv「Regularized Adjusted Plus-Minus Models for Evaluating and Scouting Football (Soccer) Players using Possession Sequences」、https://arxiv.org/html/2407.17832 、取得日 2027-01-02。出典の別: 学術論文
