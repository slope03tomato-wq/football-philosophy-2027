---
title: VAR導入の効果は未導入リーグを対照に置く差の差で設計する
layer: 3
category: analysis
tags: [var, referee, difference-in-differences]
status: draft
country: Norway
language: en
source_type: 学術論文
---

# VAR導入の効果は未導入リーグを対照に置く差の差で設計する

## 原則

VAR導入前後の単純比較は、同時期の判定基準の変更・プレースタイルの変化・無観客期と混ざる。未導入のリーグやカテゴリーを対照に置き、両群の変化の差（差の差、DiD）で読み、導入前のトレンドが平行だったかを先に確かめる。

## 判断基準

- 対照群は同じ国の下部リーグなど、審判文化と競技環境が近くVARだけが違う集団を選ぶ。導入時期が国ごとにずれる場合は、そのずれ自体を設計に使う
- 導入前を複数シーズン取り、両群の指標（PK・レッド・イエロー・ファウル）が平行に動いていたか図で示す。平行でなければDiDの前提が崩れている
- VARの対象（得点、PK、ダイレクトレッド、人違い）と対象外（イエロー等）を分ける。対象外まで動けば、審判の閾値全体が変わる波及効果の候補として別に論じる
- 判定の正確さと判定の件数を分ける。PKが増えたことは「正しくなった」ことと同義ではなく、正解率の検証は映像レビューによる別データが要る
- ハンドボールの解釈変更のように、VARと同時に変わった運用ルールを年表化し、切り分けられない部分は結論に含めない

## 実際のプレー例

- イングランドでは、VAR導入後のプレミアリーグ（2023-24）と導入前の同リーグ（2018-19）を、VAR未導入のチャンピオンシップを対照にDiDで比べた研究があり、DiD推定値はイエロー+0.37枚／試合、レッド+0.07枚／試合、PK+0.07本／試合で、いずれもp<0.001だった。著者らは、対象であるレッドとPKの増加は明確な誤りの発見を反映しうる一方、対象外のイエローの増加は審判行動への間接的影響の可能性にとどまり、決定的な因果効果は引くべきでないとしている。なおこの設計は導入前1シーズンと導入後1シーズンの比較であり、導入前トレンドの平行性はこの2時点だけでは検証できない点が弱さである
- トルコ・スーパーリーグの導入前1,224試合（2014–2018）と導入後1,412試合（2018–2022）、計2,636試合の前後比較では、ファウル・イエロー・オフサイドが減りPKが増え（いずれもp<0.001）、レッドと得点には有意差がなかった。対照群がないため、リーグ全体の時代変化とVARの効果は分離できない。同じ数字でも設計で言えることが変わる例である

## 指標の限界

DiDは「VARがなければ両群が平行に動いたはず」という仮定に依存し、リーグ間の選手層・審判団の違いは調整しきれない。件数の変化は選手側の適応（ペナルティエリア内で手を引く等）も含むため、審判だけの効果とは読めない。正確さの評価には、判定の正誤を独立にラベルしたデータが別途必要である。

## 関連ノート

- batch7/analysis/d-02-natural-experiments-empty-stadiums-rule-changes.md（自然実験一般の読み方）
- batch1/setpiece/screen-legality-var-set-pieces.md（セットプレーにおけるVAR判定）
- batch4/analysis/c-10-coding-definitions-reliability-double-check.md（判定ラベルの信頼性）

## 参照

- ノルウェー／英語、Johansen et al.「When technology meets judgment」（Frontiers in Psychology掲載研究のECSS学会要旨）、https://www.ecss2006.com/ASP/CONGRESS/TOOLS/Scientific_Programme/Sessions_Abstract_Read.asp?mySessionID=OP-AP16&myAbstractID=380 、取得日 2027-01-02。出典の別: 学術論文の学会要旨
- トルコ／英語、Akdağ et al.「Evaluating the Impact of Video Assistant Referee Implementation in Football: A Four-Season Analysis of Match Performance Trends」Applied Sciences（OUCI書誌・要旨）、https://ouci.dntb.gov.ua/en/works/4zXXQjkr/ 、取得日 2027-01-02。出典の別: 学術論文（要旨）
