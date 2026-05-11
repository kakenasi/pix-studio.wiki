# カード

カードゲームシステムの命令群です。カードのロード・配置・反転・移動・ルーレット・カードバトル・パック取得などを管理します。

## ロード・配置

### card.load(index, front, back, x, y)

カードを生成して指定位置に配置します。

| 引数 | 型 | 説明 |
|---|---|---|
| index | 数値 | カードインデックス |
| front | 文字列 | 表面画像 |
| back | 文字列 | 裏面画像 |
| x | 数値 | X 座標 |
| y | 数値 | Y 座標 |

```
card.load(0, "card\\01_front.png", "card\\01_back.png", 320, 240)
```

## カード操作

### card.flip(index, time)

カードを反転します(表 ⇔ 裏)。

| 引数 | 型 | 説明 |
|---|---|---|
| index | 数値 | カードインデックス |
| time | 数値 | 反転時間 |

### card.front(index, time)

カードを表向きにします。

### card.back(index, time)

カードを裏向きにします。

### card.move(index, time, x, y)

カードを指定位置へ移動します。

| 引数 | 型 | 説明 |
|---|---|---|
| index | 数値 | カードインデックス |
| time | 数値 | 移動時間 |
| x | 数値 | 移動先 X |
| y | 数値 | 移動先 Y |

### card.scale(index, time, sx, sy)

カードを拡大縮小します(% 指定)。

| 引数 | 型 | 説明 |
|---|---|---|
| index | 数値 | カードインデックス |
| time | 数値 | 変化時間 |
| sx | 数値 | 横拡大率 % |
| sy | 数値 | 縦拡大率 % |

## ルーレット・抽選

### card.roulette(p0, p1, p2, time, count)

カードルーレット(回転式抽選)を実行します。

| 引数 | 型 | 説明 |
|---|---|---|
| p0, p1, p2 | 数値 | ルーレット設定 |
| time | 数値 | 時間 (0で60) |
| count | 数値 | 回数 (0で0) |

### card.get.id(p0, p1, p2)

カード ID を取得します。

## カード取得 (パック)

### card.get.pack(...)

パックを開封してカードを取得します。可変引数でファイル名 (Load) または ID (Add) を指定。

```
card.get.pack("pack\\common.pack", 1001, 1002)
```

### card.get.pack.all()

利用可能なすべてのカードを取得します(テスト用)。

### card.get.pack.silent(...)

`card.get.pack` のサイレント版(演出なし)。

### card.get.pack.random(count, ...)

ランダムに `count` 枚のカードを取得します。

| 引数 | 型 | 説明 |
|---|---|---|
| count | 数値 | 取得枚数 |
| ... | 文字列/数値 | 候補ファイル名または ID |

## カード判定

### card.check.id(id)

指定 ID のカードを所持しているか判定します。所持 1、未所持 0 が `ChoiceName` に格納されます。

| 引数 | 型 | 説明 |
|---|---|---|
| id | 数値 | カード ID |

```
card.check.id(1001)
if ChoiceName = 1 then goto have_card
```

### card.check.lastwincard.id()

最後の勝ち取得カード ID を `ChoiceName` に格納します。

### card.check.lastfacehp()

最後の対戦相手 HP を `ChoiceName` に格納します。

## カードゲーム

### card.engine(p0, p1, p2, p3, p4)

カードバトルを起動します。選択結果は `ChoiceName` に格納されます。

```
card.engine(...)
```

### card.engine.start()

カードプールを生成して開始準備をします。

## デッキ管理

### card.deck.manager(p0)

デッキマネージャを開きます。

### card.image.generator()

カード画像を一括生成します。

## グローバル保存

### card.load.global()

グローバルプールから現在のプレイヤープールに読み込みます。

### card.save.global()

現在のプレイヤープールをグローバルプールに保存します。
