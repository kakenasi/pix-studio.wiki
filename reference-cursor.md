# マウスカーソル

マウスカーソルの差し替えと、クリッカブルマップ機能を提供します。

## mousecursor_set(file, x, y)

マウスカーソルを画像で差し替えます。

| 引数 | 型 | 説明 |
|---|---|---|
| file | 文字列 | カーソル画像ファイル |
| x | 数値 | ホットスポット X オフセット |
| y | 数値 | ホットスポット Y オフセット |

```
mousecursor_set("cursor\\custom.png", 0, 0)
```

## mousecursor_reset()

カーソルを既定に戻します。

```
mousecursor_reset()
```

## select_mouseclick(file, x, y)

クリッカブルマップを表示し、マウスクリックを待機します。クリック後、以下の組み込み変数が自動的に設定されます。

- `_X` — クリック位置の X 座標
- `_Y` — クリック位置の Y 座標
- `_LAYER` — クリックされたレイヤー番号
- `_COLOR` — クリック位置の色情報
- `_SELECT` — アイコンセレクト値

### クリッカブルマップの仕組み

表示用画像 (フルカラー) と判定用マスク画像 (グレースケール) のペアで構成されます。

| 表示画像 | 判定用マスク画像 |
|---|---|
| ![表示画像](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/08/★EV_MIK_050_レイヤー分け結合_縮小.png) | ![マスク画像](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/08/EV_MIK_050_mask.png) |

クリック位置の色をマスク画像から取得し、`_COLOR` 変数に格納します。シナリオではこの値で分岐します。

| 引数 | 型 | 説明 |
|---|---|---|
| file | 文字列(省略可) | クリックマップ画像 |
| x | 数値(省略可) | 表示 X |
| y | 数値(省略可) | 表示 Y |

```
select_mouseclick("map\\area.png", 0, 0)
// クリック後
if _SELECT = 1 then goto area_a
if _SELECT = 2 then goto area_b
```
