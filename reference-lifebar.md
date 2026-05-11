# ライフバー

HP ゲージ等を表示するライフバー UI を管理します。複数のバーをバー番号で識別します。

## lifebar_load(no, file)

ライフバーを生成します。

| 引数 | 型 | 説明 |
|---|---|---|
| no | 数値 | バー番号 |
| file | 文字列 | フレーム画像ファイル |

```
lifebar_load(0, "lifebar\\frame.png")
```

## lifebar_position(no, x, y)

ライフバーの表示位置を設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| no | 数値 | バー番号 |
| x | 数値 | X 座標 |
| y | 数値 | Y 座標 |

```
lifebar_position(0, 100, 50)
```

## lifebar_open(no) / lifebar_close(no)

ライフバーを開閉します。

| 引数 | 型 | 説明 |
|---|---|---|
| no | 数値 | バー番号 |

## 値設定

### lifebar_set(no, value)

ライフバーの値を設定します (アニメーション付き)。

### lifebar_setdirect(no, value)

アニメーションなしで即時設定します。

### lifebar_setauto(no, value)

自動増減モードでの値設定。

### lifebar_setmax(no, value)

ライフバーの最大値を設定します。

### lifebar_setlevel(no, value)

レベル値を設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| no | 数値 | バー番号 |
| value | 数値 | 値 |

```
lifebar_setmax(0, 100)
lifebar_set(0, 100)
lifebar_set(0, 50)  // 半分まで減少 (アニメ付き)
```

## 増減

### lifebar_add(no, value) / lifebar_sub(no, value)

値を加算/減算します。

| 引数 | 型 | 説明 |
|---|---|---|
| no | 数値 | バー番号 |
| value | 数値 | 増減値 |

```
lifebar_sub(0, 10)  // ダメージ
lifebar_add(0, 30)  // 回復
```

## モード

### lifebar_levelmode(no, mode)

レベル表示モードを切り替えます。

### lifebar_soundmode(no, mode)

サウンドモードを設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| no | 数値 | バー番号 |
| mode | 数値 | モード値 |
