# ボイス

ボイス (キャラクターのセリフ等) の再生と制御を行います。`voice.*` は通常ボイス、`voice.background.*` はテキスト終了後も鳴り続ける背景ボイスです。

## voice.play(channel, file)

ボイスを再生します。`file` を空にすると停止と同じ動作になります。

| 引数 | 型 | 説明 |
|---|---|---|
| channel | 数値 | チャネル番号 |
| file | 文字列 | ボイスファイル名 |

```
voice.play(0, "voice\\ch01_001.ogg")
```

## voice.stop(channel)

ボイスを停止します。

| 引数 | 型 | 説明 |
|---|---|---|
| channel | 数値 | チャネル番号 |

```
voice.stop(0)
```

## voice.background.play(channel, file)

バックグラウンドボイスを再生します。

| 引数 | 型 | 説明 |
|---|---|---|
| channel | 数値 | チャネル番号 |
| file | 文字列 | ボイスファイル名 |

```
voice.background.play(0, "voice\\bg_breath.ogg")
```

## voice.background.stop(channel)

バックグラウンドボイスを停止します。

| 引数 | 型 | 説明 |
|---|---|---|
| channel | 数値 | チャネル番号 |

```
voice.background.stop(0)
```

## voice.random.play(channel, file1, file2, ...)

候補ファイルからランダムに 1 つ選んで再生します。

| 引数 | 型 | 説明 |
|---|---|---|
| channel | 数値 | チャネル番号 |
| file1, file2, ... | 文字列 | ボイス候補ファイル |

```
voice.random.play(0, "voice\\a.ogg", "voice\\b.ogg", "voice\\c.ogg")
```

## voice.position(file, x, y, z)

ボイスの 3D 位置を設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| file | 文字列 | 対象ボイスファイル |
| x | 数値 | X 位置 % |
| y | 数値 | Y 位置 % |
| z | 数値 | Z 位置 % (奥行き) |

```
voice.position("voice\\ch01_001.ogg", 30, 50, 100)
```
