---
title: 映像タグ付けは分類体系と二重チェックで信頼性を担保する
layer: 3
category: analysis
tags: [video-tagging, taxonomy, reliability]
status: draft
country: International
language: en
source_type: 実務ガイド
---

# 映像タグ付けは分類体系と二重チェックで信頼性を担保する

## 原則

映像タグ付けは、試合映像を時刻・選手・チーム・結果付きの構造化データへ変える作業で、分類体系（スキーマ）の質がそのまま分析の質になる。典型的な体系はパス、シュート、デュエル、セットプレー、GK、局面のカテゴリに、結果・開始／終了位置・部位などの付加フィールドを持つ。信頼性は、定義合意→タグ付け→難判定レビュー→監査→既知事実との照合という層で担保する。

## 判断基準

- タグ付け前に定義・付加フィールド・境界事例を合意し、途中で定義を変えたら版を分ける
- 分析用は最寄り秒で足りることが多いが、AI学習用はフレーム単位の時刻と、推測でなく要確認フラグが要る
- 同じ試合を2組が独立にタグ付けし、合計でなくイベント単位で一致率（kappa）を測る
- ゴール数と最終スコアのような既知事実との照合を納品前に入れる

## 実際のプレー例

- Liu et al.（2013）では、熟練したOptaオペレーター2組が同じスペインリーグの試合をタグ付けし、チームイベントのkappaは0.92と0.94、GKアクションは0.92と0.86、時刻差は平均0.06秒だった
- 専門家でも完全一致はしないため、ゼロエラーをうたう提供者は現実を述べていないと判断する

## 関連ノート

- batch4/analysis-b/06-event-definition-provider-differences.md（定義の書き方）
- 05-analysis/halftime-video-one-or-two-scenes.md（映像の使い方。本ノートはタグ付け基盤）

## 参照

- 国際／英語、Train Matricx「Football Data Tagging Services: A Buyer's Guide」、https://trainmatricx.com/blog/football-data-tagging-services-match-event-tagging-guide、取得日 2027-01-02。出典の別: 実務ガイド
