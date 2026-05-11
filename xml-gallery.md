# ギャラリー XML

CG 鑑賞モード (ギャラリー画面) のレイアウトを定義します。

**実装**: `script/CGallerySystem2.cpp`
**読み込み元**: 既定 `system\gallery\gallery.xml` (`pix.xml` の `<gallery file="..."/>` 参照)
**スクリプトから起動**: `gallery.open()`

## ルート `<cgmode>`

```xml
<cgmode x="100" y="100"
        stepx="260" stepy="160"
        column="4" row="3"
        cgfolder="cg\">

    <next x="1200" y="640" file="ui\next.png" over="ui\next_over.png" on="ui\next_on.png"/>
    <prev x="80" y="640" file="ui\prev.png" over="ui\prev_over.png" on="ui\prev_on.png"/>

    <empty file="ui\empty.png"/>

    <thumbnail empty="ui\thumb_empty.png" folder="thumbnail\"/>
    <event folder="event\"/>

    <achievement x="100" y="700" division="10" width="20" skip="2" zerosuppress="1" font="ui\num.png"/>
</cgmode>
```

## ルート要素属性

| 属性 | 型 | 説明 |
|---|---|---|
| `x`, `y` | int | サムネ表示開始位置 |
| `stepx`, `stepy` | int | 1 枚毎の間隔 |
| `column` | int | 列数 |
| `row` | int | 行数 |
| `cgfolder` | string | CG ファイルが配置されているフォルダ |

## ナビゲーションボタン

### `<next>` / `<prev>`

| 属性 | 型 | 説明 |
|---|---|---|
| `x`, `y` | int | ボタン位置 |
| `file` | string | 通常時画像 |
| `over` | string | ホバー時画像 |
| `on` | string (任意) | 押下時画像 |

## 表示画像

### `<empty>` — 未開放枠画像

| 属性 | 型 | 説明 |
|---|---|---|
| `file` | string | 未開放時に表示する画像 |

### `<thumbnail>` — サムネ設定

| 属性 | 型 | 説明 |
|---|---|---|
| `empty` | string | 空白サムネ画像 |
| `folder` | string | サムネディレクトリ |

### `<event>` — イベント CG フォルダ

| 属性 | 型 | 説明 |
|---|---|---|
| `folder` | string | イベント CG ディレクトリ |

## 達成率カウンタ

```xml
<achievement x="100" y="700" division="10" width="20" skip="2" zerosuppress="1" font="ui\num.png"/>
```

| 属性 | 型 | 説明 |
|---|---|---|
| `x`, `y` | int | 表示位置 |
| `division` | int | 数字スプライト分割数 (フォント画像の桁数) |
| `width` | int | 1 桁の幅 |
| `skip` | int | 字間 |
| `zerosuppress` | int | ゼロサプレス (0/1) |
| `font` | string | 数字スプライト画像 |
