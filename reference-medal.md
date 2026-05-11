# メダル

実績 (メダル) システムの管理を行います。

## medalopen()

メダル一覧画面を開きます。

```
medalopen()
```

## medalclose()

メダル一覧画面を閉じます。

```
medalclose()
```

## medal(id)

指定 ID のメダルを取得します。

| 引数 | 型 | 説明 |
|---|---|---|
| id | 数値 | メダル ID |

```
// クリア時にメダル獲得
medal(1)
```

## resetmedaldata()

メダルポジションをリセットします (データ追加位置を 0 に戻す)。

```
resetmedaldata()
```

## addmedaldata(...)

メダルデータを 1 件追加します (現実装では実際の登録処理はコメントアウトされ、ポジションだけ進める形になっています)。

| 引数 | 型 | 説明 |
|---|---|---|
| ... | 文字列の可変列 | メダル情報 |

## getmedalnumber(var)

獲得済みメダル数を変数に格納します。

| 引数 | 型 | 説明 |
|---|---|---|
| var | 識別子 | 格納先変数 |

```
getmedalnumber(medal_count)
if medal_count >= 10 then goto unlock_ending
```
