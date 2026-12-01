# Shiten（FSD #10）の技術構成

Shitenは、iPhoneの前方カメラで検出した車・自転車・歩行者と白線を、OpenStreetMap由来の道路に重ねて3D表示する走行可視化アプリ。道路の形は地図から、実際にそこにいる車や人はカメラから取得する。

このリポジトリは技術者向けの構成資料。2026年12月1日に確認した開発版のSwiftコード、Xcodeプロジェクト、同梱Core MLモデルを基にしている。

## 全体の構成

```mermaid
flowchart TD
    camera["前方カメラ"] --> detect["YOLO26n<br/>物体の種類と枠"]
    camera --> lanes["TwinLiteNet+ Large<br/>白線・走行可能領域"]
    camera --> depth["Depth Anything 3 Small<br/>相対深度"]
    detect --> tracks["ByteTrack ＋ Apple Vision<br/>コマをまたぐ追跡ID"]
    tracks --> distance["接地点・対象の大きさ・深度<br/>自車からの距離と横位置"]
    depth --> distance
    sensors["GPS・モーションセンサー"] --> pose["自車位置・進行方向<br/>カルマンフィルターと道路照合"]
    osm["OpenStreetMap<br/>端末内の地域パック"] --> pose
    lanes -->|"観測できた境界"| pose
    distance --> world["WorldModel / BEVFusion<br/>対象の位置・速度・向き"]
    pose --> world
    osm --> scene["SceneState<br/>道路・自車・周辺の対象"]
    pose --> scene
    lanes -->|"観測した白線"| scene
    world --> scene
    scene --> draw["RealityKit<br/>3D走行画面"]
```

平面地図には別の経路がある。OpenFreeMapからスタイルとタイルを読み込み、MapLibre Nativeで描画する。3D画面では端末内の道路データから形状を組み立てるため、平面地図が表示できることと、その地点の3D道路が用意できていることはそれぞれ別の条件になる。

## iPhone上で使う3つのAIモデル

| 同梱モデル | 入力 | 出力と使い方 |
| --- | --- | --- |
| **Ultralytics YOLO26n**（`YOLO26.mlpackage`） | 640 × 640 | 画像上の矩形、クラス番号、確信度。歩行者、自転車、車、バイク、バス、トラックなどの検出に使う。条件が合う入力では地平線付近の拡大画像も処理し、遠くの小さな対象を探す。 |
| **TwinLiteNet+ Large**（`TwinLiteNetPlus_large.mlpackage`） | 640 × 384 | 白線と走行可能領域の2種類の画素マスク。Swift側で白線候補を曲線にして、最近の画像でも確認できる境界を3D路面に重ねる。 |
| **Depth Anything 3 Small**（`DepthAnythingV3Small.mlpackage`） | 504 × 504 | 各画素の相対的な奥行き。路面上の幾何学的な距離と照合して尺度を合わせ、対象までの距離推定を補う。 |

3モデルはXcodeのビルド時にコンパイルし、実行時にAppleのCore MLから呼び出す。CPU・GPU・Neural Engineを利用可能とする設定で、各演算の割り当てはCore MLが決める。

## 撮影から追跡、3D座標への変換

1. **カメラとセンサーの時刻をそろえる。** AVFoundationで背面広角カメラの映像を取得し、Core VideoとCore Imageでモデル入力を作る。Core Locationの位置・速度・進行方向と、Core Motionの重力・回転情報を画像の時刻に合わせる。
2. **物体を検出してIDをつなぐ。** YOLOの枠をSwift実装のByteTrackに渡す。位置、移動、枠の重なりに加えて、車体中央の色も照合する。検出の更新間隔などの条件が合えば、Apple Visionの `VNTrackObjectRequest` で中間画像を追い、最大3対象の対応付けを補助する。条件を満たした自転車の候補があれば1枠を割り当てる。
3. **自車から見た位置をメートルに換算する。** 枠の下端に見える接地点、カメラの取付高さと角度、車種や人のおおよその大きさ、利用できる深度を組み合わせる。画面端で車体が切れ、接地点や全幅が見えない場合は使える手掛かりが変わる。
4. **地図上の自車位置を求める。** カルマンフィルターでGPSの揺れを抑え、軌跡と道路のつながりをHMM／Viterbiで照合する。道路上の左右位置には、条件に応じてカメラで捉えた白線も使う。GPS更新の合間は車速・旋回から動きを推定する。
5. **周囲の対象を地図に置いて描く。** `WorldModel` と `BEVFusion` が追跡IDごとの位置と速度をまとめ、自車の動きを補正する。3D車体の向きは対象の移動履歴や道路方向から推定する。地図が利用できるときの `SceneState` の座標は東・北・上をメートルで表す。RealityKitは描画コマの間を補間し、車・人・白線・道路を表示する。

## 画面、地図配信、録画

| 機能 | 使用技術と担当 |
| --- | --- |
| 3D道路と地域パック | OpenStreetMapの道路・交差点・進行方向・登録車線数などをもとに構築。独自形式 `.srpk` を端末に保存する。標準で東京都心の一部を同梱し、追加エリアはOverpass APIなどから取得できる。 |
| 平面地図 | OpenFreeMapが配信する地図タイルとスタイルをMapLibre Nativeで表示する。 |
| 走行画面 | Swift、SwiftUI、一部UIKitで構成。「3D＋カメラ」「3D＋地図」「3Dのみ」「地図のみ」「地図＋カメラ」の5モード。 |
| 録画と再生 | AVAssetWriterでHEVCのMOV動画を作成。フレーム時刻、GPS、モーション、処理・認識の記録をJSONLに保存し、同じ録画を使うリプレイで照合できる。 |
| 注意喚起 | 相対位置と相対速度から接近を評価し、条件に応じてPHASEの方向音とCore Hapticsの振動で知らせる。 |
| 負荷の調整 | カメラ撮影はフルHD・30fpsが目標。物体検出、車線、深度、地図更新、画面描画はそれぞれの周期で動く。端末の温度や処理間隔に応じて車線・深度の実行頻度を下げる。 |

## 技術レビューで見比べる出力

| 見えている症状 | 同じ時刻で見比べるもの |
| --- | --- |
| 対向車が途中で消える | YOLOの生の検出枠 → ByteTrackの追跡ID → 3Dに渡した対象。検出段階と追跡段階のどちらで欠けたかを調べられる。 |
| 枠は合っているのに3D車体が回る | 同じIDの距離・横位置・速度 → 自車の旋回 → 推定した車体の向き。YOLOの矩形から車体の向きは直接得られない。 |
| 2車線が1車線に見える | 実写の白線 → TwinLiteNet+のマスク → 抽出した境界曲線 → OSMの登録車線数 → 3Dの描画。カメラで見える線と地図に登録された車線数には、それぞれ異なる誤差や欠落がある。 |

## 開発版での実装位置

| 担当 | アプリ本体の主なモジュール・型 |
| --- | --- |
| 撮影と入力の同期 | `ShitenCaptureIOS`、`LiveDriveController` |
| Core MLと物体追跡 | `ShitenMLIOS`、`ShitenPerception`、`ByteTracker`、`VehicleImageMotion` |
| 車線・距離・周囲の状態 | `ShitenLanes`、`ShitenDistance`、`ShitenWorld`、`PerceptionPipeline` |
| 自車位置と道路 | `ShitenLocalization`、`ShitenRoad`、`ShitenTiles`、`MapSceneSource` |
| 画面描画 | `ShitenScene`、`SceneStateInterpolator`、`ShitenRenderIOS`、`FSDSceneView` |

アプリのビルドにはXcodeとSwift Package Managerを使う。モデルの準備や変換にはPython、PyTorch、Ultralytics、coremltoolsを使用。AntigravityとDevinは開発支援、ColabとGPUは学習・実験、iOSシミュレーター・XCTest・走行リプレイは検証で使う。BoT-SORTは別の比較用プロジェクトで試した候補で、この開発版の通常走行時はByteTrackと条件付きのApple Visionが追跡を担当する。

## 公式資料

- 地図データと表示は [OpenStreetMap](https://www.openstreetmap.org/about)、[Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API)、[OpenFreeMap](https://openfreemap.org/)、[MapLibre Native](https://maplibre.org/maplibre-native/ios/latest/documentation/maplibre/)。
- 物体検出と追跡は [Ultralytics YOLO26](https://docs.ultralytics.com/models/yolo26)、[ByteTrack](https://github.com/FoundationVision/ByteTrack)、[Apple Vision](https://developer.apple.com/documentation/vision)。
- 白線と奥行きのモデルは [TwinLiteNet+](https://github.com/chequanghuy/TwinLiteNetPlus)、[Depth Anything 3](https://github.com/ByteDance-Seed/Depth-Anything-3)。
- iPhone上のモデル実行と3D描画は [Core ML](https://developer.apple.com/documentation/coreml)、[RealityKit](https://developer.apple.com/documentation/realitykit)。
