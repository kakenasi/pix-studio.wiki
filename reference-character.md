# キャラクター (立ち絵)

`chara` 系命令は立ち絵管理用の高レベル API です。フォルダ名・キャラ名・サイズ・衣装名でファイルパスを構成し、表示・自動配置・消去を行います。

## 立ち絵の表示例

![立ち絵の出力例](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/06/画面サンプル.png)

## 表情差分の例

| 普 | 泣 | 喜 | 驚 |
|---|---|---|---|
| ![普](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/06/水着_普.png) | ![泣](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/06/水着_泣.png) | ![喜](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/06/水着_喜.png) | ![驚](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/06/水着_驚き.png) |

## フォルダ構成

`chara_folder` / `chara_name` / `chara_size` / `chara_clothes` でパスを組み合わせてファイルを解決します。

![フォルダ構成図](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2019/07/image-32.png)

## chara(layer, file, x, y, sx, sy, angle) / chara_auto

立ち絵レイヤーに画像を読み込みます。`file` を空文字にすると消去 (フェードアウト) します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | キャラレイヤーオフセット番号 |
| file | 文字列 | ファイル名 (空文字で消去) |
| x | 数値(省略可) | X 座標 |
| y | 数値(省略可) | Y 座標 |
| sx | 数値(省略可) | 横拡大率 % |
| sy | 数値(省略可) | 縦拡大率 % |
| angle | 数値(省略可) | 回転角度 |

座標を省略すると、現在画面に表示されているキャラ数に応じて等間隔配置されます (画面幅 ÷ キャラ数+1)。

```
chara(0, "ch01_happy")
chara(1, "ch02_smile")
chara(0, "")  // ch01 を消去
```

`chara_auto` は同名の別名です。

## charaoff()

画面上の全立ち絵をフェードアウトで消去します。

```
charaoff()
```

## chara_folder(layer, folder) / charafolder

キャラのベースフォルダ名を設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | キャラレイヤー |
| folder | 文字列 | フォルダ名 |

## chara_name(layer, name) / charaname

キャラ名サブパスを設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | キャラレイヤー |
| name | 文字列 | キャラ名 |

## chara_clothes(layer, clothes) / characlothes

衣装サブパスを設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | キャラレイヤー |
| clothes | 文字列 | 衣装名 |

## chara_size(layer, size, x, y) / charasize

サイズサブパスとオフセットを設定します。

| 引数 | 型 | 説明 |
|---|---|---|
| layer | 数値 | キャラレイヤー |
| size | 文字列 | サイズ名 |
| x | 数値 | X オフセット |
| y | 数値 | Y オフセット |

```
chara_folder(0, "ch01")
chara_name(0, "heroine")
chara_clothes(0, "uniform")
chara_size(0, "L", 0, 0)
chara(0, "happy")
// 上記設定により ch01\\heroine_uniform_L_happy.png のような構成で読み込まれる
```
