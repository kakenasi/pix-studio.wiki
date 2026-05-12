# その他 (NText / Thread / Debug / Movie)

各種ユーティリティ・補助命令の解説です。

## NText (流れるテキスト)

ニコニコ動画風の流れるテキストを表示します。

### ntext(text)

流れるテキストを 1 件生成します。

| 引数 | 型 | 説明 |
|---|---|---|
| text | 文字列 | 表示テキスト |

```
ntext("わーい")
ntext("888888")
```

### clearntext()

すべての流れるテキストを削除します。

```
clearntext()
```

---

## Thread (並列実行)

別スレッドでスクリプトブロックを並列実行します。

### thread.create() { ... }

ブロック `{ ... }` を別スレッドとして起動します。本スレッドはブロック内をスキップします。

```
thread.create() {
    // ここは並列実行される
    bgm.play("loop.ogg", 0, 0)
    wait.frame(60)
    layer.fade.in(0, 100, 60)
}
// 本スレッドはここから続行
```

### thread.delete()

現バージョンでは未実装 (引数を消費するだけ)。

---

## Debug (デバッグ)

### debugvariable(var1, var2, ...)

複数の変数の現在値を `name=value` 形式で連結し、デバッグ通知ウィンドウに表示します。

| 引数 | 型 | 説明 |
|---|---|---|
| var1, var2, ... | 識別子 | 監視する変数名の可変列 |

```
debugvariable(score, hp, mp)
// 通知に "score=100\nhp=50\nmp=20" のような表示
```

### debugkamisama(var)

単一変数の `name=value` を通知表示します。

| 引数 | 型 | 説明 |
|---|---|---|
| var | 識別子 | 監視する変数名 |

```
debugkamisama(score)
```

### burunyanex(stage)

ぶるにゃんミニゲームを起動します。終了するまで待機します。

| 引数 | 型 | 説明 |
|---|---|---|
| stage | 数値 | ステージ番号 |

```
burunyanex(1)
// 終了後:
// _SCORE = ゲームスコア
// _HISCORE = ハイスコア
// _STGCLEAR = ステージクリアフラグ
```

組み込み変数 `_SCORE` `_HISCORE` `_STGCLEAR` に結果が格納されます。

---

## Movie (旧)

### movie(file, x, y, sx, sy)

動画ファイルを CG レイヤーで再生します。スキップ可能。位置・スケール省略時は画面フィット。

| 引数 | 型 | 説明 |
|---|---|---|
| file | 文字列 | 動画ファイル |
| x | 数値(省略可) | X 座標 |
| y | 数値(省略可) | Y 座標 |
| sx | 数値(省略可) | 横拡大率 % |
| sy | 数値(省略可) | 縦拡大率 % |

```
movie("movie\\op.mp4")
```

新形式の `layer.movie.play` を推奨します。
