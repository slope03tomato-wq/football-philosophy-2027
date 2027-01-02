---
title: GPS/IMU加速度計指標（PlayerLoad等）の妥当性
layer: 3
category: principles
tags: [gps, imu, playerload, validity, reliability]
status: draft
country: United Kingdom
language: en
source_type: academic-thesis-abstract
---

# GPS/IMU加速度計指標（PlayerLoad等）の妥当性

## 原則
PlayerLoadは3軸加速度計のベクトル変化を累積した任意単位の指標で、距離や速度では捉えにくい加速・方向転換・接触を含む「機械的負荷の総量」を狙う。英国Hull大学の博士論文要旨（抄録範囲）では、トレッドミル漸増走で再テスト信頼性ICC0.80〜0.97、変動係数CV4.2〜14.8%と中〜高く、個人内では心拍・酸素摂取量とほぼ完全な相関（r=0.92〜0.98）を示した。一方、選手間では相関が無〜中程度（r=-0.43〜0.33）であり、選手同士の負荷比較には注意が要る。

装着位置も値を変える。肩甲骨間（通常のベスト位置）では重心付近よりPlayerLoadが有意に低く出て、各平面（前後・左右・垂直）の寄与率も変わる。つまりPlayerLoadは「身体が受けた絶対負荷」ではなく、「その位置のセンサーが拾った動きの累積」である。合成指標である以上、何が増えて値が上がったかは分解しなければ分からない。

## 判断基準
- **個人内の変化に使う**: 同じ選手・同じユニット・同じ装着位置での経時変化が最も信頼できる。選手間ランキングは避ける。
- **ユニットを固定する**: 考察として、機体差と装着の緩みはノイズになるため、選手ごとにユニットを割り当て、ベストのフィットを統一する。
- **距離・速度と併記する**: PlayerLoadだけでは高速走行の有無が分からない。総距離や高速走行距離と並べて、乖離の理由を考える。
- **平面分解は慎重に**: 肩甲骨位置のデータから下肢の動きを推論することには原研究が注意を促している。
- **試合後半の比に注目する**: PlayerLoad÷総距離（移動効率）が各ハーフ終盤に上がる現象が報告されており、疲労の兆しとして読める可能性がある。ただし傷害予測として確立したわけではない。
- **任意単位を他社と比較しない**: メーカーごとに算出法が違うため、数値の絶対値をクラブ間で比べない。

## 実際のプレー例
- 小さいグリッドのポゼッションでは総距離は少ないのにPlayerLoadが高い。方向転換と加減速の密度が理由であり、「距離が少ないから軽い」と誤読しないための典型例である。
- 同じ試合で2人のCBのPlayerLoadが大きく違う場合、まず装着位置とユニットの緩み、次にプレースタイル（競り合いの多さ）を確認する。考察として、体力差と即断しない。
- 後半終盤に距離あたりPlayerLoadが上がる選手は、同じ距離をより荒い動きでこなしている可能性がある。交代判断の補助信号にはなるが、単独で決めない。

## 関連ノート
- 13-internal-external-load-uncoupling（外的負荷としての位置づけ）
- batch5/physical/03-high-speed-running-gps-thresholds（速度閾値の設計）
- batch5/physical/04-acceleration-deceleration-load（加減速負荷そのもの）

## 参照
- United Kingdom / 英語, University of Hull博士論文要旨 Barrett「The utility of PlayerLoad in soccer」, https://hull-repository.worktribe.com/output/4221298/the-utility-of-playerload-in-soccer-an-examination-of-the-reliability-validity-determinants-and-the-within-match-patterns , 取得日2027-01-02, 出典の別: 学術論文要旨のみ（論文PDF全文は未読、要旨範囲）
- Spain・Portugal / 英語, 系統的レビュー「Load Measures in Training/Match Monitoring in Soccer」（合成指標の解釈の複雑さ）, https://www.mdpi.com/1660-4601/18/5/2721 , 取得日2027-01-02, 出典の別: 学術レビュー（本文実読）
