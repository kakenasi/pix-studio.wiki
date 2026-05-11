# マネー (所持金 / 借金)

所持金・借金額を管理する命令群です。AdvMoney UI を開いている時は値変更がアニメーション付きで表示されます。組み込み変数 `_MONEY` と `_REPAYMENT` に値が反映されます。

## 所持金 UI

### money_open()

所持金 UI を開きます。

```
money_open()
```

### money_close()

所持金 UI を閉じます。

```
money_close()
```

### money_set(money, repayment)

所持金と借金額を同時に設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| money | 数値 | 所持金 |
| repayment | 数値 | 借金額 |

```
money_set(1000, 500)
```

### money_add(value) / money_sub(value)

所持金を加算/減算します。UI が開いている場合はアニメーション表示されます。

| 引数 | 型 | 説明 |
|---|---|---|
| value | 数値 | 増減額 |

```
money_add(100)
money_sub(50)
```

## ミニ所持金 UI

### minimoney_open() / minimoney_close()

ミニサイズの所持金 UI を開閉します。

### minimoney_add(value) / minimoney_sub(value)

ミニ UI 経由で所持金を増減します。

```
minimoney_open()
minimoney_add(100)
```

## 借金

### repayment_add(value) / repayment_sub(value)

借金額を増減します。

| 引数 | 型 | 説明 |
|---|---|---|
| value | 数値 | 増減額 |

```
repayment_add(10000)  // 借金 +10000
repayment_sub(5000)   // 借金 -5000 (返済)
```

## 組み込み変数

| 変数 | 意味 |
|---|---|
| `_MONEY` | 現在の所持金 |
| `_REPLAYMENT` | 現在の借金額 |
