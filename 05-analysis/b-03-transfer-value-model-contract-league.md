---
title: 移籍市場価値は年齢・契約残・リーグ係数の積で読む
layer: 3
category: analysis
tags: [transfer-value, contract, market-model]
status: draft
country: Switzerland
language: en
source_type: 学術論文
---

# 移籍市場価値は年齢・契約残・リーグ係数の積で読む

## 原則
移籍金は選手の実力価格ではなく、契約解除の補償である。残り契約が長いほど売り手が強く、満了が近づくと価値は非線形に落ちる。年齢（再販可能性と残りピーク年数）、所属リーグ・クラブの競技／経済水準、買い手の支払能力が乗算的に効くため、同じ実力でも置かれた文脈で価格は数倍変わる。

## 判断基準
- 価値を比べるときは、まず契約残年数をそろえる。残り1年と残り4年を実力差として読まない
- 下位リーグの好成績は、リーグ係数で割り引いてから上位リーグの選手と比べる。係数は国際大会での当該国クラブ成績やリーグの支出水準から作られる
- 買い手が裕福なほど同じ選手でも高くなる（売り手が相手の懐を見る）ため、成立価格を選手固有の価値と同一視しない
- 若手の高値は現在の実力でなく将来の再販オプション込みと読む。年齢が上がるほどその上乗せは消える
- モデル推定と実額が大きく離れたら、流動性の緊急需要・監督との不和・同ポジション補強済みなどモデル外要因を探す

## 実際のプレー例
- CIESのモデルは5大リーグの有償移籍1,790件（2012年7月〜2020年1月）で、買い手の経済力を入れない場合R²約81%、入れると約85%まで説明した。価格の8割超は客観変数で説明でき、残りが個別事情である
- 変数は選手側（契約残・年齢・代表歴・キャリア推移・出場時間や得点等の実績）、クラブ側（競技水準＝所属リーグ水準含む、経済水準＝直近の移籍投資）、文脈（移籍シーズンのインフレ）に分かれる
- 残り契約が短いスターが「格安」で移るのは実力の値引きではなく、翌年無償になる権利の前倒し購入である

## 指標の限界
有償移籍だけを学習するため、無償・レンタル・育成選手の価値は外挿になる。バイアウト条項、代理人手数料、肖像権、給与水準は価格に混ざるが分離しにくい。過去の市場で学習したモデルは、市場全体のバブル／冷え込みを「正しい価格」として追認する。

## 関連ノート
- batch7/analysis/b-04-wage-bill-league-position-correlation.md（賃金側の市場読み）
- batch4/analysis/c-04-recruitment-data-shortlist-funnel.md（候補絞り込みの工程）

## 参照
- Switzerland／英語、CIES Football Observatory「Monthly Report n°53 - Scientific evaluation of the transfer value of football players」、https://football-observatory.com/IMG/pdf/mr53en.pdf 、取得日 2027-01-02。出典の別: 学術論文
- Switzerland／英語、CIES Football Observatory「Scientific assessment of football players' transfer value」、https://football-observatory.com/IMG/pdf/note01en.pdf 、取得日 2027-01-02。出典の別: 学術論文
