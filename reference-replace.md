# テキスト置き換え

テキスト表示時に特定の文字列を別の文字列に動的置換します。プレイヤー名の差し込み等に使用します。

## replace_set(from, to) / setreplacetext(from, to)

`from` の出現をすべて `to` に置き換える置換ルールを登録します。

| 引数 | 型 | 説明 |
|---|---|---|
| from | 文字列 | 置換元 |
| to | 文字列 | 置換先 |

```
// {NAME} を「太郎」に置換するルールを登録
replace_set("{NAME}", "太郎")

// 以降のテキスト表示で {NAME} が自動的に「太郎」になる
```

## replace_clear(from) / removereplacetext(from)

登録済みの置換ルールを削除します。

| 引数 | 型 | 説明 |
|---|---|---|
| from | 文字列 | 削除対象の置換元 |

```
replace_clear("{NAME}")
```
