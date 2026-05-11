# ゲームデータセレクタ XML

スプライトベースのセーブ/ロード画面のレイアウトを定義します。ルートタグ名は呼び出し時のカテゴリ (`"save"` `"load"` 等) で可変です。

**実装**: `script/CGameDataSelector.cpp::CGameDataSelector(xml)`
**読み込み元**: `pApp->GetSettingFile()` (`xml` 引数がルートタグ名)

## ルート要素 (例: `<save>` / `<load>`)

```xml
<save x="0" y="0"
      itemx="100" itemy="100"
      stepx="0" stepy="200"
      column="1" row="4"
      pagemax="5"
      voice="voice\save_open.ogg">

    <base file="select\bg.png"/>
    <sound open="se\open.ogg" close="se\close.ogg" ok="se\ok.ogg" delete="se\delete.ogg"/>

    <empty file="card\empty.png" over="card\empty_over.png"/>
    <data file="card\data.png" over="card\data_over.png"/>
    <autosave file="card\auto.png" over="card\auto_over.png"/>

    <messagefont x="260" y="60" width="800" height="120"
                 size="16" color="#CCCCCC"
                 edgecolor="#000000" shadowcolor="#000000"/>
    <datefont x="260" y="20" size="14" color="#888888"/>
    <titlefont x="260" y="40" size="20" color="#FFFFFF"/>

    <thumbnail x="10" y="10"/>
    <datano x="0" y="0" file="card\no.png"/>

    <prev x="80" y="640" file="ui\prev.png" over="ui\prev_over.png"/>
    <next x="1200" y="640" file="ui\next.png" over="ui\next_over.png"/>
    <back x="20" y="20" file="ui\back.png" over="ui\back_over.png"/>
    <dustbox x="1200" y="20" file="ui\dust.png" over="ui\dust_over.png"/>
</save>
```

## ルート要素属性

| 属性 | 型 | 説明 |
|---|---|---|
| `x`, `y` | int | シート表示位置 |
| `itemx`, `itemy` | int | データカード基準位置 |
| `stepx`, `stepy` | int | グリッド間隔 |
| `column` | int | 列数 |
| `row` | int | 行数 |
| `pagemax` | int | 最大ページ数 |
| `voice` | string | 起動時 voice ファイル |

## `<base>` — シート背景

| 属性 | 型 | 説明 |
|---|---|---|
| `file` | string | 背景画像 |

## `<sound>` — UI 効果音

| 属性 | 用途 |
|---|---|
| `open` | パネル開く |
| `close` | パネル閉じる |
| `ok` | OK 確定 |
| `delete` | 削除 |

## データカード画像

### `<empty>` — 空データカード

| 属性 | 型 | 説明 |
|---|---|---|
| `file` | string | 通常時画像 |
| `over` | string | ホバー時画像 |

### `<data>` — データ存在カード

`<empty>` と同形式。

### `<autosave>` — オートセーブカード

`<empty>` と同形式。

## フォント

### `<messagefont>` — メッセージフォント

| 属性 | 型 | 説明 |
|---|---|---|
| `x`, `y` | int | テキスト位置 |
| `width`, `height` | int | 領域サイズ |
| `size` | int | フォントサイズ |
| `color` | `#RRGGBB` | 文字色 |
| `edgecolor` | `#RRGGBB` | 縁取り色 |
| `shadowcolor` | `#RRGGBB` | 影色 |

### `<datefont>` — 日付フォント

| 属性 | 型 | 説明 |
|---|---|---|
| `x`, `y` | int | 位置 |
| `size` | int | フォントサイズ |
| `color` | `#RRGGBB` | 文字色 |

### `<titlefont>` — タイトルフォント

`<datefont>` と同形式。

## その他

### `<thumbnail>` — サムネ位置

| 属性 | 型 | 説明 |
|---|---|---|
| `x`, `y` | int | サムネ表示位置 |

### `<datano>` — データ番号画像 (`useDataNo=true` の時のみ)

| 属性 | 型 | 説明 |
|---|---|---|
| `x`, `y` | int | 位置 |
| `file` | string | 数字画像 |

### ナビゲーションボタン

`<prev>` `<next>` `<back>` `<dustbox>` — 全削除ゴミ箱ボタン。

| 属性 | 型 | 説明 |
|---|---|---|
| `x`, `y` | int | 位置 |
| `file` | string | 通常時画像 |
| `over` | string | ホバー時画像 |

## ダイアログ設定

データセレクタ内部のダイアログは `<dialog>` ルートから取得します。`<overwrite>` `<load>` `<save>` `<delete>` 等のサブカテゴリそれぞれが以下の構造を持ちます:

```xml
<dialog>
    <overwrite x="640" y="360" file="dialog\overwrite.png">
        <yes x="540" y="450" normal="dialog\yes.png" over="dialog\yes_over.png"/>
        <no x="740" y="450" normal="dialog\no.png" over="dialog\no_over.png"/>
        <close x="850" y="280" normal="dialog\close.png" over="dialog\close_over.png"/>
    </overwrite>
    <!-- ... -->
</dialog>
```

詳細は [ダイアログ XML](xml-dialog) の「グラフィックダイアログ XML」セクションを参照してください。
