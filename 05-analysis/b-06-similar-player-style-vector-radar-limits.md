---
title: 類似選手検索は標準化した距離で出しレーダーの形で判断しない
layer: 3
category: analysis
tags: [similarity-search, style-vector, radar-chart]
status: draft
country: England
language: en
source_type: 理論メディア
---

# 類似選手検索は標準化した距離で出しレーダーの形で判断しない

## 原則
類似選手検索は、選手を指標ベクトルにして距離の近い順に並べる作業である。生の距離は数値の大きい指標（パス数など）に支配されるため、各指標を集団のばらつきで割って標準化してから測る。レーダーチャートはそのベクトルの表示法にすぎず、多角形の面積や形は選手の性質ではない。

## 判断基準
- 標準化していない距離のランキングは使わない。パス10本差とタックル5回差の重みが逆転する
- 指標の選択が答えを決めるため、守備指標を入れていない検索で「似たMF」と言わない。入れた指標一覧を結果に添える
- 量（全部2倍やる選手）と型（配分の形）を分けたいときは、距離でなく方向（コサイン類似度等）も併せて見る
- レーダーは軸の順序を固定し、面積で比べない。強い軸同士を隣に置くだけで面積は膨らむ
- 比較母集団（同ポジション・同リーグ・最低分数）が違うレーダー同士を重ねて比べない

## 実際のプレー例
- パス68・タックル7・シュート3・好機創出5のMFに対し、パスだけ10少ない候補Xとタックルだけ5少ない候補Yでは、生距離はYが近い（5対10）が、標準化するとXが近い（1.02対2.43）。スカウトの直感と合うのは後者である
- 全指標がちょうど2倍の選手は型が同じでも距離は大きく離れる。「忙しい」と「違う型」の混同が距離検索の典型的な落とし穴である
- 攻撃指標だけのFWレーダーではプレス型FWが平凡に見える。載っていない仕事は図の中に存在しない

## 指標の限界
イベント指標の類似は、速度・位置取り・気質・ボール外の動きの類似を保証しない。チーム戦術が指標を作るため、移籍先で同じベクトルが再現するとは限らない。指標を増やすほど距離の差は均され（次元の呪い）、「全員そこそこ遠い」結果になりやすい。

## 関連ノート
- batch4/analysis/c-04-recruitment-data-shortlist-funnel.md（検索結果を候補へ絞る工程）
- batch7/analysis/b-05-minutes-weighted-player-comparison.md（ベクトル各成分の信頼度）

## 参照
- England／英語、Football Data Science「Who plays most like him? Measuring player similarity with distance」、https://www.footballdatascience.co.uk/learn/player-similarity-distance 、取得日 2027-01-02。出典の別: 理論メディア
- England／英語、PyMC Labs「Radar Plots Must Die」、https://www.pymc-labs.com/blog-posts/radar-plots-must-die 、取得日 2027-01-02。出典の別: 理論メディア
