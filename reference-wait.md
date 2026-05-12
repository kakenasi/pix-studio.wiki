# ウェイト

各種待機命令です。

## 新形式

### wait.frame(frames)

指定フレーム数 (1F = 1/60秒) 待機します。

```
wait.frame(60)
```

### wait.key()

OK/CANCEL キー (またはクリック) を待ちます。

```
wait.key()
```

### wait.key.frame(frames) / wait.frame.key(frames)

指定フレーム数待機 (キャンセル可)。

```
wait.key.frame(180)
```

### wait.bgm()

BGM の再生終了まで待機。

### wait.voice(channel)

指定チャネルのボイス再生終了まで待機。

```
wait.voice(0)
```

### wait.layer(layer)

指定レイヤーの処理完了まで待機。`-1` で全レイヤー対象。

```
wait.layer(0)
wait.layer(-1)
```

### wait.staffroll()

スタッフロール終了まで待機。

## 旧形式

### wait(frames)

旧形式のウェイト命令。フレーム数指定。

```
wait 60
```

### waitms(ms)

ミリ秒指定のウェイト (約 1/60 秒 = 1 フレーム単位に丸めて待機)。

| 引数 | 型 | 説明 |
|---|---|---|
| ms | 数値 | ミリ秒 |

```
waitms(900)  // 約 60F
```

### kwait(frames)

キャンセル可能なフレーム待機。

```
kwait(180)
```

### kwait2(frames)

`kwait` と同様だが、`IsPushCancel` と `IsNextButton` 両方でキャンセル可能。

```
kwait2(180)
```

### kwaitms(ms)

ミリ秒指定のキャンセル可能ウェイト。

```
kwaitms(3000)
```

### waitbgm() / bgmwait()

BGM 再生終了まで待機 (キャンセル可、最高速スキップで即抜け)。

```
waitbgm()
```

### keywait()

OK/CANCEL キー押下まで待機。

```
keywait()
```

### waitlayerdone(layer)

指定レイヤーの処理完了まで待機。`-1` で全レイヤー。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | レイヤー番号 (-1 で全) |

```
waitlayerdone(-1)
```
