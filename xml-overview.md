# XML 設定ファイル — 概要

pix-studio の各種 UI レイアウト・ボタン構成・多言語テキストは XML ファイルで定義されます。本ページではルート設定 `pix.xml` (および `pix.pixsettings`) の構造と、参照されるサブ XML ファイルの一覧を解説します。

> **補足**: ゲームのプレイ状態 (フラグ、所持金、既読など) は cereal JSON でシリアライズされる別経路で保存されます。XML は **UI レイアウト・ボタン構成・テキスト多言語化** を担当します。

## ルート設定 `<game>` (pix.xml)

ゲーム全体の基本情報と、サブ設定 XML への参照を含みます。

### ゲーム情報

| タグ | 型 | 説明 |
|---|---|---|
| `<title>` | text | ゲームタイトル (既定 `"TEST"`) |
| `<windowtitle>` | text | ウィンドウバーに表示するタイトル |
| `<description>` | text | ゲームの説明 |
| `<datafolder>` | text | データフォルダ名 (既定 `"data"`) |
| `<save folder="..." extension="...">` | string×2 | セーブフォルダと拡張子 (既定 `"tss"`) |

### 既定値

```xml
<default>
    <language>jpn</language>           <!-- jpn|eng|sc|tc -->
    <messagewindow alpha="70"/>        <!-- 初期不透明度 -->
    <bgm volume="70"/>                 <!-- 初期 BGM 音量 -->
</default>
```

### スクリーン

```xml
<screen width="800" height="600" bpp="32" fps="60"/>
```

| 属性 | 型 | 説明 |
|---|---|---|
| `width` | int | 画面横解像度 |
| `height` | int | 画面縦解像度 |
| `bpp` | int | ビット深度 (通常 32) |
| `fps` | int | 目標フレームレート (通常 60) |

### ネットワーク

```xml
<network>
    <information>https://example.com/info</information>
    <update>https://example.com/update</update>
    <updateinformation>https://example.com/changelog</updateinformation>
    <updatefile>https://example.com/files</updatefile>
</network>
```

### バージョン・デバッグ

```xml
<version>100</version>   <!-- 整数 ×100 (1.00) -->
<debug>0</debug>          <!-- 1=デバッグ有効 -->
```

### サブ XML への参照

```xml
<setting>
    <system file="..."/>
    <config file="..."/>
    <dialog file="..."/>
    <menu file="..."/>
    <backlog file="..."/>
    <script file="scripts\scripts.xml"/>
    <download file="pix\download\jp\download.xml"/>
    <messagewindow file="..."/>
    <select file="..."/>
    <nameplate file="..."/>
    <chapter file="..."/>
    <gaiji file="..."/>
    <replace file="..."/>
    <voice file="pix\system\voice.xml"/>
    <gallery file="..."/>
    <scene file="..."/>
    <extra file="..."/>
    <bgm file="..."/>
    <font>BIZ-UDPMinchoM.ttc</font>
    <font>...</font>
</setting>
```

各 `file` 属性で参照されるサブ XML の仕様は以下のページを参照してください:

## サブ XML 設定一覧

| 用途 | ページ | デフォルト読込位置 |
|---|---|---|
| ボイス設定 | [ボイス XML](setting.voice) | `pix\system\voice.xml` |
| メッセージウィンドウ | [メッセージウィンドウ XML](xml-messagewindow) | `pix\messagewindow\jp\messagewindow.xml` |
| メニュー (上下) | [メニュー XML](xml-menu) | `pix\menu\...` |
| バックログ | [バックログ XML](xml-backlog) | `pix\backlog\...` |
| ダイアログ | [ダイアログ XML](xml-dialog) | `pix\dialog\config.xml` / `language.xml` / `style.xml` |
| システムコンフィグ | [システムコンフィグ XML](xml-config) | `pix\systemConfig\config.xml` |
| ノーマルコンフィグ | [ノーマルコンフィグ XML](xml-normalconfig) | `config.xml` (カテゴリ別ルート) |
| BGM モード | [BGM モード XML](xml-bgmmode) | `pix\bgm\...` |
| エキストラ | [エキストラ XML](xml-extra) | `pix\extra\extra.xml` |
| ImGui スタイル | [ImGui スタイル XML](xml-imgui-style) | `pix\dialog\style.xml` / `pix\systemConfig\style.xml` |
| ギャラリー | [ギャラリー XML](xml-gallery) | `system\gallery\gallery.xml` |
| シーンリプレイ | [シーンリプレイ XML](xml-scene) | `system\scene\scene.xml` |
| メダル | [メダル XML](xml-medal) | (setting XML の `<medalmode>` セクション) |
| 男気メーター | [男気メーター XML](xml-otokogi) | (setting XML の `<otokogi>` セクション) |
| DVS バイブ | [DVS XML](xml-dvs) | (setting XML の `<dvs>` セクション) |
| セーブ/ロード | [セーブロード XML](xml-saveload) | `pix\dialog\<lang>\dialog.xml` 等 |
| データセレクタ | [データセレクタ XML](xml-gamedataselector) | (setting XML のカテゴリ別ルート) |

## 共通規約

### 色指定

色は文字列で `#RRGGBB` 形式 (`#FFCC00` など) で指定します。`CStringScanner::GetStrColor` が解釈します。

### 不透明度

`alpha` 属性は **0〜100 のパーセント値** で指定します (内部で `/100.0f` に変換)。

### ファイルパス

サブ XML 内の `file` 属性は、ルート設定の対応するフォルダ (`Get***InfoFolder()`) からの相対パスで解決されます。例: `messagewindow` の `<font file="...">` の `file` は `pDefaultSettings->GetMessageWindowFolder()` 配下から探索されます。

Windows パス区切りは `\\` (バックスラッシュ 2 つ) で記述します。

### 多言語テキスト

多言語対応箇所では以下のような構造を取ります。

```xml
<text id="someKey">
    <jpn>日本語テキスト</jpn>
    <eng>English text</eng>
    <sc>简体中文</sc>
    <tc>繁體中文</tc>
</text>
```

### ルートタグ名の可変性

多くのファイルでルートタグ名は呼び出し側からの `xml` 引数で可変です (例: `"messagewindow"`, `"advtopmenu"`, `"mainconfig"`, `"save"`)。同一スキーマで複数 XML / 複数ルートを共存させる設計になっています。
