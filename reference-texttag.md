# テキストタグ

メッセージウィンドウに表示する本文中で使用できるインラインタグ群です。XML 風の書式で記述します。

## テキスト関係

### `<font size="+N">` / `<font size="-N">` — 文字サイズ変更

テキストのサイズを拡大・縮小します。

```
通常<font size=+1>大きく</font>通常
通常<font size=-1>小さく</font>通常
```

| 属性 | 値 | 説明 |
|---|---|---|
| `size` | `+1`〜`+2` / `-1`〜`-2` | 拡大・縮小の段階 |

**拡大の表示例**
![文字サイズ拡大の例](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/12/img_5c07dcef23646-e1544019217287.png)

**縮小の表示例**
![文字サイズ縮小の例](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/12/img_5c07dd76270f5-e1544019348867.png)

### `<font color="#XXXXXX">` — 文字色変更

```
普通の色<font color="#FFCC00">黄色</font>普通の色
```

| 属性 | 値 | 説明 |
|---|---|---|
| `color` | 16進カラー | `#RRGGBB` 形式 |

**表示例**
![文字色変更の例](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/12/img_5c07ddb58cedc-e1544019419366.png)

### `<wait time="N"/>` — 表示一時停止

テキスト表示を指定ミリ秒だけ停止します。

```
ここで<wait time="600"/>止まる
<wait time="60">遅く表示</wait>
```

| 属性 | 値 | 説明 |
|---|---|---|
| `time` | 数値 | ミリ秒単位 |

### `<ruby text="...">` — ルビ振り

漢字などにルビ(ふりがな)を付与します。

```
<ruby text="ぶんしょう">文章</ruby>
```

| 属性 | 値 | 説明 |
|---|---|---|
| `text` | 文字列 | ふりがな |

**表示例**
![ルビ振りの例](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/12/img_5c07de2b0edb3-e1544019523861.png)

### `<gaiji no="N"/>` — 外字表示

外字テーブルから 1 文字を表示します。

```
<gaiji no=1/>
```

| 属性 | 値 | 説明 |
|---|---|---|
| `no` | 数値 | 外字番号 |

**表示例**
![外字表示の例](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/12/img_5c07ec818aa07-e1544023221319.png)

### `<br>` — 改行

```
1 行目<br>2 行目
```

**表示例**
![改行の例](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/12/img_5c08060f8d5cb-e1544029743496.png)

## サウンド関係

### `<se file="..."/>` — 効果音再生

テキスト表示中に SE を鳴らします。

```
<se file="se\\20_RPG\\音波.ogg"/>
```

### `<hse file="..."/>` — 特殊効果音

`se.h.*` 系の音量設定で再生されます。

### `<bgse file="..."/>` / `<bghse file="..."/>` — 背景 SE / 背景 H 用 SE

背景音として鳴らします。

### `<bgm file="..." loopin="N"/>` — BGM 再生

```
<bgm file="bgm\\cr_bgm01.ogg" loopin="0"/>
```

| 属性 | 値 | 説明 |
|---|---|---|
| `file` | 文字列 | BGM ファイルパス |
| `loopin` | 数値 | ループ開始サンプル |

### `<bgmonce file="..."/>` — BGM 一度だけ再生

ループせず 1 回だけ再生します。

## エフェクト関係

### `<shake/>` — 画面振動

```
<shake/>
```

### `<shake>テキスト</shake>` — 範囲指定振動

指定範囲のテキスト表示時に画面を揺らします。

```
<shake>びっくり</shake>した！
```

### `<shake power="N" time="N"/>` — 振動詳細指定

| 属性 | 値 | 説明 |
|---|---|---|
| `power` | 数値 | 振幅 |
| `time` | 数値 | 期間(フレーム) |

```
<shake power="60" time="30"/>
```
