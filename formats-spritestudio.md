# SpriteStudio アニメーション

pix-studio は **SpriteStudio Ver.3** (株式会社ウェブテクノロジ) のアニメーションフォーマットに対応しています。エフェクト・キャラ動作・UI 演出等に使用できます。

**対応バージョン**: SpriteStudio Ver.3 系で出力されたファイル
**製造元**: 株式会社ウェブテクノロジ http://www.webtech.co.jp/

## ファイル形式

SpriteStudio がエクスポートする以下のファイルを読み込めます。

| 拡張子 | 形式 | 内容 |
|---|---|---|
| `.ssa` | バイナリ | アニメーションデータ |
| `.ssax` | XML (テキスト) | アニメーションデータ (人間可読版) |
| `.sss` | バイナリ | 静止画 (スプライト集合) データ |
| `.sssx` | XML (テキスト) | 静止画データ (人間可読版) |
| `.ssf` | テキスト | プロジェクト内ファイルパス情報 |

> SpriteStudio Ver.2 形式の `.ssa` も、フォーマットバージョンを判定するだけでそのまま読み込めます。

## 対応機能

SpriteStudio Ver.3 系では以下が利用できます。

- **パーツ階層** — 親子関係のあるパーツ構造
- **不透明度ブレンド**
- **当たり判定パーツ**
- **サウンドパーツ**
- **カラーブレンド (乗算)**

## 制限事項

| 項目 | 制限 |
|---|---|
| 対応形式 | SpriteStudio Ver.3 系 (Ver.1/2 用のファイルは Ver.3 互換でエクスポートし直してください) |
| OSS-SS 形式 (`.ssbp`) | 非対応 |

## ライセンス

SpriteStudio で作成したアニメーションをゲームに組み込んで使用するには、SpriteStudio 本体のライセンスが必要です。

詳細: https://www.webtech.co.jp/spritestudio/

## エディタ

SpriteStudio エディタは現在 [OPTPiX SpriteStudio](https://www.webtech.co.jp/spritestudio/) として継続販売されています。最新版では `.ssbp` (OSS-SS) 形式へのエクスポートも可能ですが、pix-studio は **Ver.3 系の SSA/SSS 形式** を扱うため、エディタ側で **Ver.3 互換形式でエクスポート** する必要があります。

## PSP 版

PSP 用ビルドでも同じ形式 (SSA/SSAX/SSS/SSSX/SSF) を扱えます。
