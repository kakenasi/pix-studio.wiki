# カレンダー

ゲーム内カレンダー UI の表示制御を行います。`calendar` と `calendar_open` の 2 系統 (第1世代/第2世代) があります。

## 第1世代カレンダー

### calendar(file, x, y)

カレンダー画像を指定して開きます。`file` を空にすると閉じます。

| 引数 | 型 | 説明 |
|---|---|---|
| file | 文字列 | カレンダー画像 (空で閉じる) |
| x | 数値 | X 座標 |
| y | 数値 | Y 座標 |

```
calendar("cal\\calendar.png", 50, 50)
calendar("")  // 閉じる
```

### calendartime(file, x, y)

カレンダーに時刻表示画像を追加します。

| 引数 | 型 | 説明 |
|---|---|---|
| file | 文字列 | 時計画像 |
| x | 数値 | X 座標 |
| y | 数値 | Y 座標 |

### calendarshow()

カレンダーを表示します。

```
calendarshow()
```

### calendarhide()

カレンダーを非表示にします。

```
calendarhide()
```

## 第2世代カレンダー

### calendar_open()

第2世代カレンダーを開きます。

```
calendar_open()
```

### calendar_close()

第2世代カレンダーを閉じます。

```
calendar_close()
```

### calendar_set()

(現状空実装。将来の拡張用)
