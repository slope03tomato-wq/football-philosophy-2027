---
title: チーム重心は位置、伸縮指数は広がりとして分けて測る
layer: 3
category: analysis
tags: [centroid, stretch-index, compactness, tracking-data]
status: draft
country: Portugal
language: en
source_type: 学術論文
---

# チーム重心は位置、伸縮指数は広がりとして分けて測る

## 原則

チーム重心（centroid）はフィールド選手の座標平均で「チームがどこにいるか」を、伸縮指数（stretch index）は各選手から重心までの距離の平均で「どれだけ広がっているか」を表す。重心が前にあることと、コンパクトであることは別の話なので、必ず2つ並べて読む。

## 判断基準

- GKは通常除き、フィールド選手10人の平均で重心を作る。含める場合は分母を明記し、含めない数字と比べない
- 伸縮指数は全体値に加え、縦方向（ゴール間）と横方向（サイド間）に分けて出す。縦に伸びたのか横に開いたのかで対策が違う
- 保持時・非保持時・遷移時を分けて集計する。混ぜた平均は、保持で開き非保持で締まるチームの性格を消す
- 集計の時間単位を固定する（研究例では30秒区間の平均）。フレーム単位の瞬間値と区間平均は比べない
- ピッチ寸法が違う試合・練習では生のメートル値を直接比べない。広いピッチでは重心も伸縮も大きく出る

## 実際のプレー例

- 形状シミュレーションの例: ローブロックは重心x=28.8m・伸縮12.5m、ハイプレスは重心x=56.5m・伸縮13.8mで、広がりは近いのに位置が約28m違う。間延びした形は重心43.0m・伸縮22.1m、チームの長さ65mまで開いた
- ポルトガルのアマチュア選手による11対11の実験では、フルピッチ（108×68m）の方がハーフピッチ（54×68m）より重心の縦位置も伸縮指数も有意に大きく、空間の大きさ自体が数字を動かすことが示された

## 指標の限界

重心は誰がどこにいるかの内訳を消す。両ウイングが開いて中盤が空いた形と、全員が均等に広がった形が同じ伸縮値になり得る。選手の体の向き・速度・相手の位置も入らないため、ライン間の空きや背後のスペースは別途見る必要がある。1人の選手が大きく外れた場合、その1人で伸縮が膨らむ点にも注意する。ラインの高さとの分離はbatch4の主題で、本ノートは重心と伸縮の測り方に絞る。

## 関連ノート

- batch4/analysis/b-04-line-height-compactness-separate.md（高さとコンパクトさの分離）
- batch4/analysis/b-01-pitch-control-time-to-intercept.md（相手も含めた空間支配）
- batch7/analysis/c-03-formation-detection-average-position-clustering.md（形そのものの分類）

## 参照

- Portugal／英語、RICYDE誌「How dots behave in two different pitch sizes?」（重心と伸縮指数の定義、フル／ハーフピッチ比較、GK除外と30秒区間平均）、https://www.redalyc.org/journal/710/71055516003/ 、取得日 2027-01-02。出典の別: 学術論文
- International／英語、Soccer Analytics「Building a Defensive Shape Analyzer」（重心・伸縮・長さ・幅の定義と3形状の数値例）、https://datafield.dev/professional-soccer-analytics/part-01/chapter-06/case-study-02.html 、取得日 2027-01-02。出典の別: 理論メディア
