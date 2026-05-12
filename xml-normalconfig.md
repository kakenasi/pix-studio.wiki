# ノーマルコンフィグ XML

スプライトボタン式のコンフィグ画面 (旧式 ImGui 非依存版) のレイアウトを定義します。`CNormalConfig` と `CSetting2` で同じ構造が使用されます。

**実装**: `config/CNormalConfig.cpp` / `script/CSetting2.cpp`
**ルートタグ名**: カテゴリ名 (例: `<mainconfig>`, `<save>`, `<load>` 等) で可変

## 画面例

| メイン | サウンド | ボイス |
|---|---|---|
| ![ノーマルコンフィグ メイン](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/07/img_5b55bacb1baa3.png) | ![サウンド](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/07/img_5b55c4484ea0a.png) | ![ボイス](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/07/img_5b55c45af27e5.png) |

## ルート要素 (例: `<mainconfig>`)

```xml
<mainconfig x="0" y="0" stepx="100" stepy="60" base="config\base.png">
    <sound>
        <over file="se\over.ogg"/>
        <click file="se\click.ogg"/>
        <cancel file="se\cancel.ogg"/>
        <open file="se\open.ogg"/>
        <close file="se\close.ogg"/>
    </sound>
    <!-- 各種ボタン・ボリューム要素 -->
</mainconfig>
```

| 属性 | 型 | 説明 |
|---|---|---|
| `x`, `y` | int | 配置基準位置 |
| `stepx`, `stepy` | int | グリッド間隔 |
| `base` | string | 背景画像 (任意) |

## `<sound>` — 効果音

```xml
<sound>
    <over file="se\over.ogg"/>
    <click file="se\click.ogg"/>
    <cancel file="se\cancel.ogg"/>
    <open file="se\open.ogg"/>
    <close file="se\close.ogg"/>
</sound>
```

## ボタン (オン/オフ切替)

各設定項目は以下のような構造を持ちます:

```xml
<dialogcheck>
    <on x="100" y="200" file="btn\on.png" over="btn\on_over.png" on="btn\on_on.png"/>
    <off x="100" y="200" file="btn\off.png" over="btn\off_over.png" on="btn\off_on.png"/>
    <base x="100" y="200" file="btn\base.png"/>
    <toggle>
        <on x="100" y="200" file="btn\toggle_on.png" over="..." on="..."/>
        <off x="100" y="200" file="btn\toggle_off.png" over="..." on="..."/>
    </toggle>
</dialogcheck>
```

### 利用可能な設定項目

| タグ | 用途 |
|---|---|
| `backlogjump` | バックログジャンプ有効 |
| `longpressskip` | 長押しスキップ |
| `clickeffect` | クリック演出 |
| `effect` | エフェクト (hi/mid/low の 3 値: `on/ona/onb/off/base`) |
| `effectmode2` | エフェクトモード2 |
| `windowmode2` | ウィンドウモード2 |
| `dramaticmode` | ドラマチックモード |
| `dialogcheck` | ダイアログ確認 |
| `network` | ネットワーク機能 |
| `gamepad` | ゲームパッド |
| `windowmode` | ウィンドウモード |
| `autosave` | オートセーブ |
| `savecheck` / `loadcheck` / `quicksavecheck` / `quickloadcheck` / `overwritecheck` / `deletecheck` / `returntitlecheck` / `exitgamecheck` | 各種確認ダイアログ |
| `voiceboost` / `voicekeep` / `voiceauto` | ボイス設定 |
| `storyskip` / `skipmode` / `skipmodealpha` / `skipmodefast` | スキップ設定 |
| `fontbold` / `fontedge` / `fontshadow` | フォント装飾 |
| `dataupload` | データアップロード |
| `userflag01` | ユーザーフラグ |
| `continueskipmode` / `continueautomode` | 継続スキップ/オート |
| `stanbyvoiceautomode` | スタンバイボイスオート |
| `automaticwindowswitch` | ウィンドウ自動切替 |
| `hvision` | H ビジョン (4値: `<on>/<ona>/<onb>/<onc>` 等) |

## タブ

```xml
<maintab x="50" y="20" file="tab\main.png" over="tab\main_over.png"/>
<texttab x="150" y="20" file="tab\text.png" over="tab\text_over.png"/>
<!-- ... -->
```

利用可能タブ: `maintab` / `texttab` / `soundtab` / `voicetab` / `specialtab` / `loadtab` / `title` / `back` / `initialize` / `exit` / `maintab2` / `charactertab1` / `charactertab2` / `savetab`

## ボリューム

ボリュームスライダー類は以下の構造:

```xml
<mastervolume>
    <volume x="100" y="200" file="vol\base.png" over="vol\base_over.png"/>
    <slider x="120" y="200" file="vol\slider.png" over="vol\slider_over.png" button="vol\sb.png"/>
    <button x="500" y="200" file="vol\button.png" over="vol\button_over.png"/>
    <mutebutton x="540" y="200" file="vol\mute.png" over="vol\mute_over.png"/>
    <base x="100" y="200" file="vol\bg.png"/>
    <area x1="100" y1="190" x2="540" y2="220"/>
    <value/>
</mastervolume>
```

### 利用可能なボリューム項目

`mastervolume` / `bgmvolume` / `sevolume` / `systemsevolume` / `hsevolume` / `voicevolume` / `bgvvolume` / `autospeed` / `messagespeed` / `windowalpha`

## サンプルテキスト・表示

```xml
<messagespeed>
    <sampletext x="600" y="200" size="24" color="#FFFFFF" text="あいうえお"/>
</messagespeed>

<windowalpha>
    <sample x="600" y="200" file="window\sample.png"/>
</windowalpha>
```

## スクロールバー

```xml
<scrollbar x="1200" y="200" buttonx="1210" buttony="220"
           file="sb\base.png" bar="sb\bar.png" barover="sb\bar_over.png"/>
```

## キャラ別ボイス

```xml
<charactervoice>
    <voice00>
        <volume x="..." y="..." file="..." over="..."/>
        <slider x="..." y="..." .../>
        <button x="..." y="..." file="..." over="..."/>
        <mutebutton x="..." y="..." .../>
        <testbutton x="..." y="..." .../>
        <base x="..." y="..." file="..."/>
        <area x1="..." y1="..." x2="..." y2="..."/>
        <value/>
    </voice00>
    <voice01>...</voice01>

    <area x1="..." y1="..." x2="..." y2="..."/>
    <scrollbar x="..." y="..." buttonx="..." buttony="..." file="..." bar="..." barover="..."/>
</charactervoice>
```

## データカード (セーブ/ロード)

```xml
<datacard basex="100" basey="100" stepx="0" stepy="200" file="card\base.png">
    <click x="0" y="0" file="card\click.png" over="card\click_over.png"/>
    <delete x="200" y="10" file="card\delete.png" over="card\delete_over.png"/>
    <thumbnail x="10" y="10" width="240" height="135"/>
    <title x="260" y="20" size="20" color="#FFFFFF"/>
    <message x="260" y="60" size="16" color="#CCCCCC"/>
</datacard>
```

## ライセンス / ネットワーク ID

```xml
<license>
    <base x="100" y="100" file="license\bg.png"/>
    <area x1="100" y1="100" x2="900" y2="500"/>
    <text x="120" y="120"/>
</license>

<network>
    <id x="100" y="500" size="14" color="#888888"/>
</network>
```

## フォントスケール

```xml
<font>
    <up x="100" y="200" file="font\up.png" over="font\up_over.png"/>
    <down x="200" y="200" file="font\down.png" over="font\down_over.png"/>
    <text x="300" y="200" size="20" color="#FFFFFF"/>
</font>
```

## シューティング系ボタン (Burunyan ミニゲーム)

```xml
<shotbutton>
    <b1 x="100" y="100" file="btn\sb1.png" over="btn\sb1_over.png"/>
    <b2 x="150" y="100" file="btn\sb2.png" over="btn\sb2_over.png"/>
    <b3 x="200" y="100" file="btn\sb3.png" over="btn\sb3_over.png"/>
    <b4 x="250" y="100" file="btn\sb4.png" over="btn\sb4_over.png"/>
</shotbutton>
```

同様に `rapidshotbutton`, `bombbutton`, `skipbutton` も `b1`〜`b4` 形式。
