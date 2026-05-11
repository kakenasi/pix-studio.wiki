# ネットワーク

オンラインニュースなどのネットワーク機能の制御です。

## network.news.open(text, p1, p2, p3)

オンラインニュースを開きます。

| 引数 | 型 | 説明 |
|---|---|---|
| text | 文字列 | ニュースタイトル/URL |
| p1, p2, p3 | 数値 | 設定パラメータ |

```
network.news.open("https://example.com/news", 0, 0, 0)
```

## network.news.close()

オンラインニュースを閉じます。

```
network.news.close()
```

## smartphone.window.notification.window()

スマートフォン通知ウィンドウを表示します(現状の実装はプレースホルダ)。
