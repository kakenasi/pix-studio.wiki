# pix-studio wiki

pix-studio の ADV スクリプトリファレンスです。シナリオ作成時のコマンド一覧として利用してください。

このリファレンスは現行ソース実装(`vs2017/src/script/`)を基準に作成し、旧公式ドキュメント (wirehead.jp) の説明やサンプルを統合しています。

## 基本

- [基本仕様](reference-syntax) — 命令の書き方、コメント、マルチステートメント、文字列、フレーム単位
- [変数・配列・演算子](reference-variable) — 変数、配列、`+`/`-`/`*`/`/`、`MOD`、`AND`/`OR`/`NOT` 等
- [制御構文](reference-flow) — `LABEL`/`GOTO`/`GOSUB`/`RETURN`/`IF`/`FOR`/`NEXT`/`MACRO`/`RAND`
- [グローバルフラグ](reference-globalflag) — `GLOBAL(N)` 永続変数
- [テキストタグ](reference-texttag) — `<font>` `<wait>` `<ruby>` `<gaiji>` `<br>` `<se>` `<bgm>` `<shake>` 等
- [システム](reference-system) — ADV メニュー、ダイアログ、ブックマーク、ランダム、タイトル、終了、`exec`

## テキスト・ウィンドウ

- [ウィンドウ](reference-window) — テキストウィンドウの開閉・パーツ切替
- [顔ウィンドウ](reference-face) — フェイス画像の表示

## レイヤー

- [レイヤー](reference-layer) — 画像のロード・ペースト・フェード・移動・動画再生
- [レイヤーカウンター](reference-layer-counter) — 数値カウンター・ゲージ
- [レイヤーフィルター](reference-layer-filter) — ガウス、モノトーン、カラー、モーションブラー
- [レイヤーマスク](reference-layer-mask) — マスク画像、マスクの移動

## サウンド

- [BGM](reference-sound-bgm) — BGM 再生・停止・フェード・ボリューム
- [SE](reference-sound-se) — 効果音 (通常 / H 用) の再生・停止・フェード
- [ボイス](reference-sound-voice) — ボイス再生・背景ボイス・位置指定

## 演出

- [スクリーン](reference-screen) — ホワイトイン/アウト、ブラックイン/アウト
- [エフェクト](reference-effect) — パーティクル、雨、スーパートランジション
- [スタッフロール](reference-staffroll) — エンドロール
- [カメラ](reference-camera) — カメラ位置、揺らし
- [ダイアログ](reference-dialog) — `<quicksave>` `<save>` `<load>` 等のシステムダイアログ

## 選択肢・ボタン・待機

- [ボタン](reference-button) — 画像ボタン、スライダー
- [選択肢](reference-select) — テキスト選択肢
- [ウェイト](reference-wait) — フレーム/キー/BGM/ボイス/レイヤー待ち

## 特殊機能

- [カード](reference-card) — カードゲームシステム
- [スマートフォン](reference-smartphone) — チャット風 UI
- [エクストラ](reference-extra) — ギャラリー、シーンリプレイ、エキストラ
- [DLC](reference-dlc) — ヌードモード、ウォーターガン
- [ネットワーク](reference-network) — オンラインニュース

## 旧コマンド

- [旧コマンド (レガシー)](reference-legacy) — `com_old.cpp` の互換用シンボル。新規シナリオでは非推奨

## 補足

- [ボイス設定](setting.voice) — voice 関連の設定
