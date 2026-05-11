# SpriteStudio アニメーション

pix-studio は **SpriteStudio Ver.3 SDK** (株式会社ウェブテクノロジ) を統合しており、SpriteStudio 製のアニメーションを再生できます。エフェクト・キャラ動作・UI 演出等に使用されます。

**実装**: `vs2017/src/graphic/SpriteStudio/`
**SDK バージョン**: SpriteStudio 3 SDK Version 3.30 (2010年)
**ホームページ**: http://www.webtech.co.jp/

## ファイル形式

SpriteStudio がエクスポートする以下のファイルを読み込めます。

| 拡張子 | 形式 | 内容 |
|---|---|---|
| `.ssa` | バイナリ | アニメーションデータ |
| `.ssax` | XML (テキスト) | アニメーションデータ (人間可読版) |
| `.sss` | バイナリ | 静止画 (スプライト集合) データ |
| `.sssx` | XML (テキスト) | 静止画データ (人間可読版) |
| `.ssf` | テキスト | プロジェクト内ファイルパス情報 |

> SpriteStudio Ver.2 形式の `.ssa` も SDK によりそのまま読み込めます (フォーマットバージョンを判定するだけで対応可能)。

## ファイル形式仕様

各形式の詳細仕様書がソースに同梱されています。

| 仕様書ファイル | 内容 |
|---|---|
| `ssa_format.txt` | SSA アニメーションフォーマット仕様 |
| `ssax_format.txt` | SSAX XML フォーマット仕様 |
| `sss_format.txt` | SSS スプライトデータ仕様 |
| `sssx_format.txt` | SSSX XML フォーマット仕様 |
| `ssf_format.txt` | SSF ファイルパスデータ仕様 |
| `ssfile_struct.h` | C/C++ ヘッダ (構造体定義) |

配置: `vs2017/src/graphic/SpriteStudio/`

## エンジン側 API (概要)

| API | 用途 |
|---|---|
| `ssaLoadFile(filename, &errorFlag)` | SSA アニメをロード |
| `sssLoadFile(filename, &errorFlag)` | SSS スプライトをロード |

実装: `ssdataload.cpp` / `ssdatalib.cpp` / `ssdataanim.cpp`

## 機能 (SDK 仕様)

SpriteStudio Ver.3.30 SDK は以下を扱えます。

- **パーツ階層** — 親子関係のあるパーツ構造
- **不透明度ブレンド** (Ver.3.15+)
- **当たり判定パーツ** (Ver.3.15+)
- **サウンドパーツ** (Ver.3.20+)
- **カラーブレンド (乗算)** (Ver.3.21 修正)

## 制限事項

| 項目 | 制限 |
|---|---|
| SDK バージョン | 3.30 (2010年) — 比較的古い |
| 対応 SpriteStudio | Ver.3 系 (Ver.1/2 用は別 SDK 必要) |
| OSS-SS 形式 (`.ssbp`) | 非対応 (公式 OSS ランタイムとは別) |
| Win32 API 依存 | なし (ヘッダはプラットフォーム非依存) |

## ライセンス

SpriteStudio 3 SDK のドキュメント・ヘッダ・サンプルプログラムは **ライセンスフリー** で利用可能です。SpriteStudio で作成したファイルをゲームタイトル開発に利用する場合に自由に使用できます。

転載・再配布は禁止。

詳細: 同梱の `readme.txt` を参照。

## PSP 版

PSP 用に最適化された `SpriteStudio_PSP/` ディレクトリも存在し、同じ形式 (SSA/SSAX/SSS/SSSX/SSF) を扱えます。

## エディタ

SpriteStudio エディタは現在 [OPTPiX SpriteStudio](https://www.webtech.co.jp/spritestudio/) として継続販売されており、最新版では `.ssbp` (OSS-SS) 形式へのエクスポートも可能です。ただし pix-studio が組み込んでいるのは **Ver.3 系の SSA/SSS 形式専用ランタイム** のため、エディタ側で **Ver.3 互換形式でエクスポート** する必要があります。

## 関連ドキュメント

| 種別 | リソース |
|---|---|
| 公式仕様書 (日本語) | `ssa_format.txt` 〜 `ssfile_struct.h` (ソース同梱) |
| エディタ | http://www.webtech.co.jp/spritestudio/ |
| サポート | salesgrp@webtech.co.jp |
