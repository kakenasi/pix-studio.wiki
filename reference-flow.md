# 制御構文

スクリプトの分岐・ジャンプ・繰り返し・マクロを扱います。

## label

ジャンプ対象となるラベルを定義します。起動時に重複チェックが行われます。

```
label title_continue
label flash01
```

## goto

指定したラベルへジャンプします。

```
goto test_01
```

## gosub / return

サブルーチン呼び出し。`return` で `gosub` の次の行に戻ります。

```
gosub flash01
goto end

label flash01
    // 何らかの処理
return
```

## if / then

条件式が真の場合に後続の処理を実行します。

```
if a = 0 then goto skip1
if a = 1 then b = 1
if a = 0 then layer.load(0, "test1.png", 0, 0)
```

[変数・配列・演算子](reference-variable) も参照してください。

## for / next

繰り返し処理を行います。

```
for j = 0 to 4
    _ichigo_command(j) = _schedule_command(j)
next
```

`step` を使うと増分を指定できます (基本構文は BASIC 系に準じます)。

## rand

乱数を取得します。スクリプトでは `random.get()` を使うのが推奨です。[システム](reference-system) を参照してください。

## macro / endmacro

マクロを定義します。`@マクロ名` で呼び出します。

```
macro mymacro
    bgm.play("a.ogg", 0, 0)
    wait.frame(60)
endmacro

// 呼び出し
@mymacro
```

`endm` も `endmacro` と同じ意味で使えます。

## end

スクリプトの実行を終了します。

```
end
```
