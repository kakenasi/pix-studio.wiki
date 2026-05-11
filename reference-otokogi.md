# 男気メーター

男気メーター UI の表示と値制御を行います。レベル値を 0〜100 で管理します。

## otokogiopen()

男気メーターを生成して開きます。

```
otokogiopen()
```

## otokogiclose()

男気メーターを閉じます。

```
otokogiclose()
```

## otokogishow()

男気メーターを表示状態にします (生成のみ、`Open` は呼びません)。

```
otokogishow()
```

## otokogihide()

男気メーターを非表示にします。

```
otokogihide()
```

## otokogilevel(value)

男気レベル値を設定します。メーターが未生成なら自動的に生成・表示します。

| 引数 | 型 | 説明 |
|---|---|---|
| value | 数値 | レベル値 (0〜100) |

```
otokogilevel(50)
otokogilevel(100)  // 最大
```

## 予約済みコマンド (現在未実装)

以下のコマンドは登録されていますが、現行ソースに対応 `case` ブロックがなく動作しません。将来の拡張用に予約されていると思われます。

- `otokogienable` / `otokogidisable`
- `otokogion` / `otokogioff`
- `otokogilow` / `otokogimid` / `otokogihigh`
- `otokogigoto` / `otokogigosub` / `otokogireturn`
