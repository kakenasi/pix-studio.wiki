# ウェイト

各種待機命令です。

## wait.frame(frames)

指定フレーム数(1 フレーム = 1/60 秒)待機します。

| 引数 | 型 | 説明 |
|---|---|---|
| frames | 数値 | 待機フレーム数 |

```
// 1 秒待つ
wait.frame(60)
```

## wait.key()

OK/CANCEL キー(またはマウスクリック)を待ちます。

```
wait.key()
```

## wait.key.frame(frames) / wait.frame.key(frames)

指定フレーム数待機しますが、キャンセル/Next 押下でスキップ可能です。`wait.frame.key` は同じ動作の別名です。

| 引数 | 型 | 説明 |
|---|---|---|
| frames | 数値 | 待機フレーム数 |

```
// 3 秒待つ(クリックでスキップ可)
wait.key.frame(180)
```

## wait.bgm()

BGM の再生が終わるまで待機します。

```
bgm.play.once("ending.ogg")
wait.bgm()
```

## wait.voice(channel)

指定チャネルのボイス再生が終わるまで待機します。

| 引数 | 型 | 説明 |
|---|---|---|
| channel | 数値 | チャネル番号 |

```
voice.play(0, "voice\\long.ogg")
wait.voice(0)
```

## wait.layer(layer)

指定レイヤーの処理(移動・フェード等)が終わるまで待機します。`-1` で全レイヤー対象。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 (-1 で全レイヤー) |

```
layer.move(0, 320, 240, 60)
wait.layer(0)
```

## wait.staffroll()

スタッフロールが終了するまで待機します。

```
staffroll.open()
// ... 各種追加コマンド ...
staffroll.close()
wait.staffroll()
```
