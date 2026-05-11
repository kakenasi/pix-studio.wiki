# スマートフォン

スマートフォンのチャット UI 風表示を制御します。

## smartphone.chat.open()

スマートフォン画面を開きます。

```
smartphone.chat.open()
```

## smartphone.chat.close()

スマートフォン画面を閉じます。

```
smartphone.chat.close()
```

## smartphone.chat.stamp(name, file)

チャットにスタンプを送信します。

| 引数 | 型 | 説明 |
|---|---|---|
| name | 文字列 | 送信者名 |
| file | 文字列 | スタンプ画像ファイル |

```
smartphone.chat.stamp("ヒロイン", "stamp\\good.png")
```

## smartphone.chat.start()

スマートフォンチャットメッセージモードを開始します。以降のテキスト表示がチャット形式になります。

```
smartphone.chat.start()
「やっほー」
smartphone.chat.end()
```

## smartphone.chat.end()

スマートフォンチャットメッセージモードを終了します。

## smartphone.chat.clear()

チャットログをクリアします。

```
smartphone.chat.clear()
```
