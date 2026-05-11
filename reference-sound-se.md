# SE (効果音)

効果音 (SE) を再生・停止・フェード・ボリューム制御します。`se.*` (通常SE) と `se.h.*` (特殊効果音、別ボリューム設定) があります。

## 通常 SE (se.*)

### se.play(slot, file, loop)

効果音を再生します。`file` を空にすると停止と同じ動作になります。

| 引数 | 型 | 説明 |
|---|---|---|
| slot | 数値 | チャネル番号 (0〜15) |
| file | 文字列 | SE ファイル名 |
| loop | 数値(省略可) | ループ回数 (0で無限ループ) |

```
se.play(0, "se\\door.ogg", 1)
se.play(1, "se\\rain.ogg", 0)  // ループ
```

### se.stop(slot)

指定スロットの SE を停止します。

| 引数 | 型 | 説明 |
|---|---|---|
| slot | 数値 | チャネル番号 |

```
se.stop(0)
```

### se.stop.all()

全 SE を停止し解放します。

```
se.stop.all()
```

### se.volume(slot, volume)

SE の音量を即時設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| slot | 数値 | チャネル番号 |
| volume | 数値 | 音量 % (0〜100) |

```
se.volume(0, 80)
```

### se.fadein(slot, speed)

SE をフェードインします。

| 引数 | 型 | 説明 |
|---|---|---|
| slot | 数値 | チャネル番号 |
| speed | 数値 | フェード時間 (0で120) |

### se.fadeout(slot, speed)

SE をフェードアウトします。

| 引数 | 型 | 説明 |
|---|---|---|
| slot | 数値 | チャネル番号 |
| speed | 数値 | フェード時間 (0で120) |

### se.fade(slot, target, speed)

SE の音量を指定値までフェードします。

| 引数 | 型 | 説明 |
|---|---|---|
| slot | 数値 | チャネル番号 |
| target | 数値 | 目標音量 % |
| speed | 数値 | フェード時間 |

```
se.fade(0, 30, 60)
```

## 特殊 SE (se.h.*)

通常 SE とは別のコンフィグで音量管理される SE です。H シーン用などに利用します。引数は通常 SE と同じです。

### se.h.play(slot, file, loop)
### se.h.stop(slot)
### se.h.stop.all()
### se.h.volume(slot, volume)
### se.h.fadein(slot, speed)
### se.h.fadeout(slot, speed)
### se.h.fade(slot, target, speed)

```
se.h.play(0, "se_h\\effect.ogg", 1)
se.h.fadeout(0, 60)
```
