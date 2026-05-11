# pix-studio wiki

pix-studio の ADV スクリプトリファレンスです。シナリオ作成時のコマンド一覧として利用してください。

このリファレンスは現行ソース実装(`vs2017/src/script/`)を基準に作成し、旧公式ドキュメント (wirehead.jp) の説明やサンプルを統合しています。

## 基本

- [基本仕様](reference-syntax) — 命令の書き方、コメント、マルチステートメント、文字列、フレーム単位
- [変数・配列・演算子](reference-variable) — 変数、配列、`+`/`-`/`*`/`/`、`MOD`、`AND`/`OR`/`NOT` 等
- [制御構文](reference-flow) — `label`/`goto`/`gosub`/`return`/`if`/`for`/`next`/`macro`/`rand`
- [グローバルフラグ](reference-globalflag) — `GLOBAL(N)` 永続変数
- [テキストタグ](reference-texttag) — `<font>` `<wait>` `<ruby>` `<gaiji>` `<br>` `<se>` `<bgm>` `<shake>` 等
- [テキスト置き換え](reference-replace) — `replace_set` / `replace_clear`
- [システム](reference-system) — ADV メニュー、ダイアログ、ブックマーク、ランダム、タイトル、終了、システムダイアログ起動

## テキスト・ウィンドウ

- [ウィンドウ](reference-window) — テキストウィンドウの開閉・パーツ切替
- [顔ウィンドウ](reference-face) — フェイス画像の表示
- [背景・CG](reference-bg-cg) — `bg` / `cg` 専用ロード命令
- [キャラクター](reference-character) — `chara` 立ち絵管理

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

- [スクリーン](reference-screen) — ホワイトイン/アウト、ブラックイン/アウト、フラッシュ、振動、スクリーンフィルタ、ムーブ・ズームパス
- [エフェクト](reference-effect) — パーティクル、雨、トランジション、エフェクトレイヤー
- [スタッフロール](reference-staffroll) — エンドロール
- [カメラ](reference-camera) — カメラ位置、揺らし、ムーブ・ズーム・アングルパス
- [ダイアログ](reference-dialog) — `<quicksave>` `<save>` `<load>` 等のシステムダイアログ XML タグ

## 選択肢・ボタン・待機

- [ボタン](reference-button) — 画像ボタン、テキスト選択肢、スライダー、アイコンセレクト、ボタン装飾
- [選択肢](reference-select) — テキスト選択肢
- [ウェイト](reference-wait) — フレーム/キー/BGM/ボイス/レイヤー待ち、ミリ秒指定

## ゲームシステム UI

- [カード](reference-card) — カードゲームシステム
- [カレンダー](reference-calendar) — カレンダー表示
- [日付](reference-date) — 日付管理
- [マネー](reference-money) — 所持金 / 借金
- [ショップ / アイテム](reference-shop-item) — 売買モード、アイテム管理
- [ライフバー](reference-lifebar) — HP ゲージ
- [メダル](reference-medal) — 実績メダル
- [スケジュール](reference-schedule) — スケジュール選択
- [ミッション](reference-mission) — ミッション選択肢
- [バイブ / DVS](reference-vibe) — バイブボタン
- [男気メーター](reference-otokogi) — 男気レベル
- [SSG (新スタジア)](reference-ssg) — アイテム取得演出

## カスタム機能

- [スマートフォン](reference-smartphone) — チャット風 UI
- [エクストラ](reference-extra) — ギャラリー、シーンリプレイ、エキストラ
- [DLC](reference-dlc) — ヌードモード、ウォーターガン
- [ネットワーク](reference-network) — オンラインニュース
- [マウスカーソル](reference-cursor) — カーソル差し替え、クリッカブルマップ
- [その他](reference-misc) — NText、Thread、Debug、旧 Movie

## 旧コマンド

- [旧コマンド (レガシー)](reference-legacy) — `com_old.cpp` の互換用シンボル一覧

## 補足

- [ボイス設定](setting.voice) — voice 関連の設定
