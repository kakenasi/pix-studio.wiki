# スケジュール

スケジュール画面を起動し、プレイヤーに 5 系統のコマンド選択を行わせます。

## schedule(max0, max1, max2, max3, max4)

スケジュール画面を起動します。各引数は 5 系統 (時間帯) それぞれのコマンド選択可能数を指定します。終了するまで自動的に待機します。

| 引数 | 型 | 説明 |
|---|---|---|
| max0 | 数値 | 1 時間帯目の最大コマンド数 |
| max1 | 数値 | 2 時間帯目の最大コマンド数 |
| max2 | 数値 | 3 時間帯目の最大コマンド数 |
| max3 | 数値 | 4 時間帯目の最大コマンド数 |
| max4 | 数値 | 5 時間帯目の最大コマンド数 |

```
schedule(1, 1, 2, 1, 1)
// プレイヤーが選択完了するまで待機
// 結果は _SCHEDULE_COMMAND(0..N-1) に格納される
```

## 組み込み変数

選択結果は以下の配列に格納されます。

| 変数 | 意味 |
|---|---|
| `_SCHEDULE_COMMAND(0)` 〜 `_SCHEDULE_COMMAND(SCHEDULE_MAX-1)` | 各枠のコマンド選択 ID |

```
schedule(1, 1, 1, 1, 1)

// 結果に応じてジャンプ
if _SCHEDULE_COMMAND(0) = 1 then goto morning_study
if _SCHEDULE_COMMAND(0) = 2 then goto morning_rest
```
