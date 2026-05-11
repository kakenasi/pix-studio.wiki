# バックログ XML

既読テキストの履歴表示画面 (バックログ) のレイアウトと装飾を定義します。

**実装**: `script/CBacklogWindow.cpp::LoadXml()`

## ルート要素 `<backlogwindow>`

| 属性 | 型 | 説明 |
|---|---|---|
| `x` | int | 表示 X 座標 |
| `y` | int | 表示 Y 座標 |
| `alpha` | int | 不透明度 (0〜100) |
| `base` | string | 背景画像 (省略可) |

## `<font>` — 本文フォント

| 属性 | 型 | 説明 |
|---|---|---|
| `x`, `y` | int | テキスト基準位置 |
| `messagex` | int | メッセージ内オフセット |
| `width` | int | テキスト幅 (既定 `screenWidth*0.7`) |
| `size` | int | フォントサイズ |
| `color` | `#RRGGBB` | 文字色 |
| `edgecolor` | `#RRGGBB` | 縁取り色 (任意) |
| `shadowcolor` | `#RRGGBB` | 影色 (任意) |
| `file` | string | フォントファイル |
| `name` | string | フォント名 |

## `<name>` — 話者名フォント

| 属性 | 型 | 説明 |
|---|---|---|
| `x`, `y` | int | 名前表示位置 |
| `size` | int | フォントサイズ |
| `file`, `name` | string | フォントファイル/名 |

## `<separator>` — ログ区切り線

```xml
<separator x="0" width="1280" color="#666666"/>
```

| 属性 | 型 | 説明 |
|---|---|---|
| `x` | int | 開始 X |
| `width` | int | 線の長さ |
| `color` | `#RRGGBB` | 線色 |

## ボタン

```xml
<button>
    <voiceswitch x="..." y="..." normal="..." over="..."/>
    <backlogjump x="..." y="..." normal="..." over="..."/>
</button>
```

| ボタン | 用途 |
|---|---|
| `voiceswitch` | ボイス再生切替 |
| `backlogjump` | バックログジャンプ |

## `<sound>` — 開閉効果音

```xml
<sound open="se\bl_open.ogg" close="se\bl_close.ogg"/>
```

## `<back>` — 閉じるボタン

```xml
<back x="1200" y="20" file="menu\close.png" over="menu\close_over.png"/>
```

## `<scrollbar>` — スクロールバー

```xml
<scrollbar x="1240" y="80" buttonx="1250" buttony="100"
           file="menu\sb.png" bar="menu\sb_bar.png" barover="menu\sb_bar_over.png"/>
```

| 属性 | 型 | 説明 |
|---|---|---|
| `x`, `y` | int | バー位置 |
| `buttonx`, `buttony` | int | つまみ位置 |
| `file` | string | バー画像 |
| `bar` | string | つまみ画像 |
| `barover` | string | つまみホバー画像 |
