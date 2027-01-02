---
title: パスネットワークは密度と中心性を分母つきで読む
layer: 3
category: analysis
tags: [pass-network, centrality, density, social-network-analysis]
status: draft
country: Portugal
language: en
source_type: 学術論文
---

# パスネットワークは密度と中心性を分母つきで読む

## 原則

パスネットワークでは選手が節点、パスが有向の辺になる。密度は「可能な組み合わせのうち実際にパスが通った割合」、中心性は「誰にボールが集まり誰から出るか」であり、両者は別の問いへの答えである。パス本数の多さそのものとは分けて読む。

## 判断基準

- 密度は辺の数÷（n×(n-1)）で出す。11人なら分母は110。交代で節点数が増えたネットワークとそのまま比べない
- 中心性は入次数（受けた本数）と出次数（出した本数）を分ける。受ける中心と配る中心は役割が違う
- 集計単位を固定する。試合全体、前後半、攻撃シーケンス単位では密度の意味が変わる
- 成功した攻撃と失敗した攻撃を分けてネットワークを作ると、形の違いが結果と結び付けて読める
- 中心性が高い選手を見たら、まずポジションで説明できるか確かめる。中央MFに集まるのは多くのチームで構造の帰結である

## 実際のプレー例

- 2015/16チャンピオンズリーグ・グループCの12試合を分析した研究では、総パス数を統制したうえで密度だけが攻撃の成否と有意に関連し、しかも関係は負だった。密度が高いチームは攻撃回数自体は少ないが、フィニッシングゾーン手前での喪失も少なかった
- 同研究の背景整理では、ポルトガル代表でもスイス代表でも入・出次数の中心は中央MFで、中心性はまずチームの組み立て構造を映すことが示されている

## 指標の限界

密度はパスの質・方向・場所を捨てている。自陣で横に回すだけでも密度は上がるため、高い密度を「良い連携」と直読しない。辺を1本でも通れば数える定義では、1本だけの関係と50本の関係が同じ重みになる。重み付け（本数やパスの価値）を変えると中心選手が入れ替わるので、定義を明記する。相手の守備配置も入らない。

## 関連ノート

- batch4/analysis/a-03-expected-threat-xt-zone-value.md（パスに場所の価値を付ける考え方）
- batch4/analysis/a-08-progressive-pass-definition-differences.md（前進パスの定義差）
- batch7/analysis/c-03-formation-detection-average-position-clustering.md（位置から見る形との対比）

## 参照

- Portugal／英語、Pina, Paulo & Araújo「Network Characteristics of Successful Performance in Association Football」Frontiers in Psychology 2017（密度・クラスタ係数・中心化の定義とUCL12試合の分析）、https://pmc.ncbi.nlm.nih.gov/articles/PMC5507993/ 、取得日 2027-01-02。出典の別: 学術論文
