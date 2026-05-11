# スクリーン

画面全体のホワイトイン/アウト、ブラックイン/アウトを行います。

## screen.white()

画面を即座に白くします。

```
screen.white()
```

## screen.white.in(time)

ホワイトインを開始します(白から元の画面に戻る)。

| 引数 | 型 | 説明 |
|---|---|---|
| time | 数値 | フレーム数 |

```
screen.white.in(60)
```

## screen.white.out(time)

ホワイトアウトします(画面が白くなる)。

| 引数 | 型 | 説明 |
|---|---|---|
| time | 数値 | フレーム数 |

```
screen.white.out(60)
```

## screen.black()

画面を即座に黒くします。

```
screen.black()
```

## screen.black.in(time) / screen.blackin(time)

ブラックインを開始します(黒から元の画面に戻る)。`screen.blackin` は同じ動作の別名です。

| 引数 | 型 | 説明 |
|---|---|---|
| time | 数値 | フレーム数 |

```
screen.black.in(60)
```

## screen.black.out(time) / screen.blackout(time)

ブラックアウトします(画面が黒くなる)。`screen.blackout` は同じ動作の別名です。

| 引数 | 型 | 説明 |
|---|---|---|
| time | 数値 | フレーム数 |

```
screen.black.out(60)
```

## 使用パターン

シーン切替の典型例:

```
screen.black.out(60)
layer.release.all()
layer.load(0, "next_bg.png", 0, 0)
screen.black.in(60)
```
