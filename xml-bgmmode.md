# BGM モード XML

BGM プレイヤー画面で使用する BGM 一覧のメタデータとサウンドファイル参照を定義します。

**実装**: `config/CSystemBGMMode.cpp` / `CSystemConfig.cpp::readBGMSettings()`
**読み込み元**: `pDefaultSettings->GetBGMInfoFile()` (`pix.xml` の `<bgm file="..."/>` 参照)

## ルート `<bgmmode>`

```xml
<bgmmode>
    <sound over="se\over.ogg" click="se\click.ogg"
           cancel="se\cancel.ogg" ok="se\ok.ogg"/>
    <default cover="bgm\default_cover.png"/>

    <bgm title="メインテーマ"
         composer="作曲者A"
         file="bgm\main.ogg"
         cover="bgm\main_cover.png"
         in="0"
         out="1234567"
         repeat="1"/>

    <bgm title="戦闘曲"
         composer="作曲者B"
         file="bgm\battle.ogg"
         cover="bgm\battle_cover.png"
         in="44100"
         out="2345678"
         repeat="1"/>
</bgmmode>
```

## `<sound>` — UI 効果音

| 属性 | 用途 |
|---|---|
| `over` | マウスオーバー |
| `click` | クリック |
| `cancel` | キャンセル |
| `ok` | OK 確定 |

## `<default>` — 既定ジャケット

| 属性 | 型 | 説明 |
|---|---|---|
| `cover` | string | カバー画像未指定時の既定画像 |

## `<bgm>` — BGM 1 件

NextSibling で複数指定可能 (BGM プレイヤー画面のリストとして表示されます)。

| 属性 | 型 | 説明 |
|---|---|---|
| `title` | string | 曲タイトル |
| `composer` | string | 作曲者名 |
| `file` | string (UTF-8) | 音源ファイル |
| `cover` | string | ジャケット画像 |
| `in` | int | ループイン (サンプル数) |
| `out` | int | ループアウト (サンプル数) |
| `repeat` | int | リピート回数/フラグ |
