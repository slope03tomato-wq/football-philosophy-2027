---
title: イベントとトラッキングの同期は時計ずれと人手誤差を分けて直す
layer: 3
category: analysis
tags: [synchronisation, event-data, tracking-data]
status: draft
country: Belgium
language: en
source_type: 研究ブログ
---

# イベントとトラッキングの同期は時計ずれと人手誤差を分けて直す

## 原則

イベントデータは「何が起きたか」、トラッキングは「全員がどこにいたか」を持ち、統合して初めて豊かな分析になる。しかし両者の時刻はそのままでは合わない。収集時計の開始ずれによる一定のバイアスと、人手アノテーションの時刻誤差が混ざるため、キックオフで一定ずれを推定してから、イベントごとにボール位置・行為者との距離などの規則で対応フレームを探す。

## 判断基準

- まず各ピリオドのキックオフ（開始5秒内でボール加速度が最大かつ行為者から2m以内）で一定ずれを除く
- 次に行動種別ごとの時間窓（セットプレー±10秒、オープンプレー±5秒など）と距離・高さのフィルタで候補を絞る
- 対応が見つからないイベントは無理に当てず未対応として残す。誤対応は後段分析を汚染する
- 速い連続プレーでは1件のずれが次へ連鎖するため、対応率だけでなく連鎖ミスを確認する

## 実際のプレー例

- ETSYは欧州1部リーグ313試合で対応率91.61%、1試合平均2.7分だった。単純な時刻一致は対応率99.83%でも正しさは保証されない
- 対応失敗の主因は時刻フィルタとボール—行為者距離フィルタで、データ誤り時に安全側へ倒す設計だと説明される

## 関連ノート

- batch4/analysis-b/05-line-breaking-pass-receipts-in-space.md（フリーズフレーム利用。同期が前提）
- batch4/analysis-b/08-broadcast-tracking-missing-data.md（位置データ側の欠損）

## 参照

- ベルギー／英語、KU Leuven DTAI「ETSY: A rule-based approach to Event and Tracking data SYnchronization」、https://dtai.cs.kuleuven.be/sports/blog/etsy:-a-rule-based-approach-to-event-and-tracking-data-synchronization、取得日 2027-01-02。出典の別: 研究ブログ
