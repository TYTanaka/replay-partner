# Replay Partner / リプレイ・パートナー

過去の自分の行動を記録・再生し、分身と協力して出口を目指す2Dパズルゲームです。全10部屋。

現在の開発対象はUnity製Windows版で、初期のブラウザ版も公開しています。

![タイトル画面](assets/title.png)

## 遊び方

- ブラウザ版: https://yuuki20170731-svg.github.io/replay-partner/
- Unity版: [配布ページ](https://github.com/TYTanaka/replay-partner/releases)からWindows版を確認できます。操作とUnityプロジェクトの起動方法は[unity/README.md](unity/README.md)を参照してください。

ブラウザ版は、1部屋を10マス×8マスで表示します。キー移動は画面端への接近で追従し、タップ移動はカメラを固定したままマップ上の目的マスへ移動します。

![ブラウザ版のタイトル画面](assets/browser-title.png)

## 仕組み

1. 最初に1人で部屋を探索し、鍵や足場スイッチを操作する。
2. Rキー、またはタイムライン下の「R」ボタンで過去に戻す。
3. 記録された行動を再生する分身が現れ、スイッチを押したり鍵を持ったりする。
4. 分身と協力しながら鍵と出口に到達する。

記録は最大3世代まで残り、4世代目からは最も古い記録が置き換わります。

## 技術構成

- Unity版: Unity / C#（Windows版）
- ブラウザ版: HTML / CSS / JavaScript（Canvas 2D、外部ライブラリ不使用）
- 効果音: Web Audio APIで生成

## ローカルで開く（ブラウザ版）

`index.html`をブラウザで開いてください。

## ライセンス

ライセンスは未設定です。

制作者: 田中 優輝 / Yuki Tanaka（千葉工業大学 情報変革科学部 認知情報科学科）
