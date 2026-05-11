# BGM

BGM(バックグラウンドミュージック)の再生・停止・フェード・ボリューム制御を行うコマンド群です。

## bgm.play(file, loopin, loopout)

BGMを再生します。ループ再生されます。`file` を空文字にするとフェードアウトします。

| 引数 | 型 | 説明 |
|---|---|---|
| `file` | 文字列 | BGMファイル名 |
| `loopin` | 数値 | ループ開始位置(サンプル) |
| `loopout` | 数値 | ループ終了位置(サンプル) |

```
// BGM再生(ループあり)
bgm.play("bgm001.ogg", 0, 0)
```

## bgm.play.once(file)

BGMをループなしで一度だけ再生します。`file` が空ならフェードアウトします。

| 引数 | 型 | 説明 |
|---|---|---|
| `file` | 文字列 | BGMファイル名 |

```
bgm.play.once("ending.ogg")
```

## bgm.stop()

BGMを停止します。

```
bgm.stop()
```

## bgm.fadein(speed)

BGMをフェードインします。`speed` を 0 にすると 120 (デフォルト) になります。

| 引数 | 型 | 説明 |
|---|---|---|
| `speed` | 数値 | フェードイン速度(フレーム) |

```
bgm.fadein(60)
```

## bgm.fadeout(speed)

BGMをフェードアウトします。`speed` を 0 にすると 120 になります。

| 引数 | 型 | 説明 |
|---|---|---|
| `speed` | 数値 | フェードアウト速度(フレーム) |

```
// 60フレームかけてフェードアウト
bgm.fadeout(60)
```

## bgm.fade(target, speed)

BGMの音量を指定値までフェードします。

| 引数 | 型 | 説明 |
|---|---|---|
| `target` | 数値 | 目標音量(%、0〜100) |
| `speed` | 数値 | フェード速度(フレーム、0で120) |

```
// 50%まで60フレームかけて下げる
bgm.fade(50, 60)
```

## bgm.volume(volume)

BGMの音量を即時設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| `volume` | 数値 | 音量(%、0〜100) |

```
bgm.volume(80)
```

## bgm.player.open()

BGMプレイヤー画面を開きます。

```
bgm.player.open()
```

## bgm.player.close()

BGMプレイヤー画面を閉じます。

```
bgm.player.close()
```
