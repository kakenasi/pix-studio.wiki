# メニュー XML (上部 / 下部)

画面上下の ADV メニュー (セーブ・ロード・コンフィグ・スキップ等のボタン群) を定義します。

**実装**: `script/CAdvMenu.h::CAdvMenu(string xml)`
**ルートタグ名**: `<advtopmenu>` または `<advbottommenu>`
**スクリプトから切替**: `menu.change.top(name)` / `menu.change.bottom(name)`

## 表示モード

```xml
<mode always="0" menuadaptive="0"/>
```

| 属性 | 型 | 説明 |
|---|---|---|
| `always` | int | 1=常時表示 |
| `menuadaptive` | int | 1=メニュー連動表示 |

## ベース画像

```xml
<base x="0" y="0" file="menu\bg.png"/>
```

## 位置 (スライドアニメーション対応)

```xml
<position x="0" y="0" width="1280" height="60" time="10" hiddenx="0" hiddeny="-60"/>
```

| 属性 | 型 | 説明 |
|---|---|---|
| `x`, `y` | int | 表示位置 |
| `width`, `height` | int | サイズ |
| `time` | int | スライド時間 (フレーム) |
| `hiddenx`, `hiddeny` | int | 非表示時の位置 |

## マウス・タッチ反応領域

```xml
<area left="0" right="1280" top="0" bottom="60"/>
<toucharea left="0" right="1280" top="0" bottom="120"/>
```

| 属性 | 型 | 説明 |
|---|---|---|
| `left`, `right`, `top`, `bottom` | int | 矩形領域 |

`area` はマウスオーバーで表示する領域、`toucharea` はタッチで表示する領域です。

## お知らせアイコン

```xml
<information x="20" y="10" time="60" file="menu\info.png"/>
```

## 汎用ボタン

各種システムボタンを以下の形式で定義します。`<tips>` で説明画像を表示できます。

```xml
<save x="20" y="10" normal="menu\save.png" over="menu\save_over.png">
    <tips x="20" y="60" file="menu\tips_save.png"/>
</save>
```

| 属性 | 型 | 説明 |
|---|---|---|
| `x`, `y` | int | ボタン位置 |
| `normal` | string | 通常時画像 |
| `over` | string | ホバー時画像 |

子要素 `<tips x y file/>` でホバー時の説明画像を指定。

### 利用可能なボタンタグ

`save` / `load` / `bookmarkload` / `bookmarksave` / `quicksave` / `quickload` / `config` / `title` / `quit` / `skip` / `backlog` / `voicekeep` / `back` / `hide` / `windowmode` / `emergencymode` / `share` / `systemmenu` / `storyselect` / `next` / `smartphone` / `menu` / `volume` / `volumemute` / `tweet`

## 特殊ボタン

### `<automode>` — オートモード

```xml
<automode x="100" y="10" normal="menu\auto.png" over="menu\auto_over.png" on="menu\auto_on.png">
    <tips x="100" y="60" file="menu\tips_auto.png"/>
    <info x="100" y="60" file="menu\info_auto.png"/>
</automode>
```

`on` 属性で ON 時画像、`<info>` で ON 時の追加表示。

### `<soundvolume>` / `<alphavolume>` — ボリューム/アルファ調整ボタン

```xml
<soundvolume x="200" y="10" normal="menu\vol.png" over="menu\vol_over.png">
    <tips x="200" y="60" file="menu\tips_vol.png"/>
    <slider x="200" y="80" margin="10" normal="menu\sl.png" cursor="menu\sl_cur.png" bar="menu\sl_bar.png"/>
</soundvolume>
```

`<slider>`:

| 属性 | 型 | 説明 |
|---|---|---|
| `x`, `y` | int | 位置 |
| `margin` | int | マージン |
| `normal` | string | ノーマル画像 |
| `cursor` | string | カーソル画像 |
| `bar` | string | バー画像 |

### `<color>` — カラーボタン

通常の `x/y/normal/over` で構成。

### `<calendar>` / `<voicerepeat>` / `<dramaticmode>` — 拡張ボタン

通常の構造 + `<tips>` / `<info>` を含む。`voicerepeat` には `hideinactive` 属性 (0/1) があります。

### `<sound>` — メニュー共通効果音

```xml
<sound over="se\over.ogg" click="se\click.ogg" open="se\open.ogg" close="se\close.ogg"/>
```

## サンプル全体構造

```xml
<advtopmenu>
    <mode always="0" menuadaptive="0"/>
    <base x="0" y="0" file="menu\top_bg.png"/>
    <position x="0" y="0" width="1280" height="60" time="10" hiddenx="0" hiddeny="-60"/>
    <area left="0" right="1280" top="0" bottom="60"/>
    <toucharea left="0" right="1280" top="0" bottom="120"/>

    <save x="20" y="10" normal="menu\save.png" over="menu\save_over.png">
        <tips x="20" y="60" file="menu\tips_save.png"/>
    </save>
    <load x="80" y="10" normal="menu\load.png" over="menu\load_over.png">
        <tips x="80" y="60" file="menu\tips_load.png"/>
    </load>
    <config x="140" y="10" normal="menu\config.png" over="menu\config_over.png">
        <tips x="140" y="60" file="menu\tips_config.png"/>
    </config>
    <automode x="200" y="10" normal="menu\auto.png" over="menu\auto_over.png" on="menu\auto_on.png">
        <tips x="200" y="60" file="menu\tips_auto.png"/>
        <info x="200" y="60" file="menu\info_auto.png"/>
    </automode>

    <sound over="se\over.ogg" click="se\click.ogg" open="se\open.ogg" close="se\close.ogg"/>
</advtopmenu>
```
