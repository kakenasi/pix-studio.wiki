# メダル XML

メダル (実績) 一覧画面のレイアウトを定義します。

**実装**: `script/CMedalSystem.cpp`
**読み込み元**: 共通 setting XML (`pApp->GetSettingFile()`) のルート `<medalmode>` セクション

## ルート `<medalmode>`

```xml
<medalmode x="100" y="100"
           stepx="200" stepy="200"
           column="5" row="3">

    <next x="1200" y="640" file="ui\next.png"/>
    <prev x="80" y="640" file="ui\prev.png"/>
</medalmode>
```

## ルート要素属性

| 属性 | 型 | 説明 |
|---|---|---|
| `x`, `y` | int | メダル表示開始位置 |
| `stepx`, `stepy` | int | グリッド間隔 |
| `column` | int | 列数 |
| `row` | int | 行数 |

## ナビゲーションボタン

### `<next>` / `<prev>`

| 属性 | 型 | 説明 |
|---|---|---|
| `x`, `y` | int | 位置 |
| `file` | string | 画像 |
