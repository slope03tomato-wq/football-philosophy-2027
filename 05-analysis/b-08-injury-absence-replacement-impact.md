---
title: 負傷離脱の影響は代替選手との差と連鎖で推定する
layer: 3
category: analysis
tags: [injury, absence, replacement-level]
status: draft
country: England
language: en
source_type: 理論メディア
---

# 負傷離脱の影響は代替選手との差と連鎖で推定する

## 原則
離脱の損失は「その選手の価値」そのものではなく、「代わりに出る選手との差×欠場分数」である。控えが厚い強豪と、代わりがユース選手の昇格組では、同じ選手の離脱でも損失が違う。さらに代替選手の出場増が次の負傷を呼ぶ連鎖まで含めて初めて全体像になる。

## 判断基準
- 影響推定は欠場者単体でなく、実際に代わりに入った選手の水準との差で計算する
- 単純な「いる試合／いない試合」の勝率比較は、相手の強さと同時離脱者を統制するまで根拠にしない
- クラブの資力（スカッド価値）を統制しない相関は、負傷が効かないように見える。富裕クラブは深さで吸収するためである
- 同ポジションの2人目・3人目の離脱は1人目より高くつく（代替の質が段階的に落ちる）前提で見積もる
- 復帰直後の選手は出場分数・関与が戻り切っていない期間を別枠で数える

## 実際のプレー例
- 6リーグ10季・858クラブシーズンの分析では、負傷負担と順位の単純相関は0.06とほぼ無関係に見えたが、スカッド価値等を統制すると、負傷負担10ポイント増で約4.5ポイント減（プレミア・ブンデス・セリエA）という関係が現れた
- 2021年1月のリヴァプールはCB3人が同時に離脱し、代替が本職でない選手や若手に落ちた。同ポジション集中離脱が損失を跳ね上げる典型である
- 予測不能な負傷を自然実験として追った研究では、負傷選手本人の復帰後の出場・関与は大きく落ちる一方、チーム全体の成績への有意な影響は検出されなかった。代替が機能する範囲では損失は吸収される

## 指標の限界
負傷データの公表精度はリーグで違い、軽傷の「欠場」には休養や移籍交渉も混ざる。因果の向き（弱いチームほど無理起用で負傷が増える）も残る。戦術変更で穴を埋めた場合、損失は数字に出ず別の場所（攻撃の厚み等）へ移る。

## 関連ノート
- batch7/analysis/b-01-plus-minus-rapm-regularisation.md（代替との差を係数で測る道具）
- batch4/analysis/c-06-substitution-expected-impact-game-state.md（交代の期待効果）

## 参照
- England／英語、withqwerty「Availability Is the Best Ability」、https://www.withqwerty.com/research/availability/ 、取得日 2027-01-02。出典の別: 理論メディア
- Colombia／英語、Santiago Velasquez「Workforce Substitutability: Evidence from Professional Football」、https://santivelasquezb1.github.io/files/Workforce_Substitutability.pdf 、取得日 2027-01-02。出典の別: 学術論文
