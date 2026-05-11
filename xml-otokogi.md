# 男気メーター XML

男気メーター UI の見た目とボタンを定義します。

**実装**: `script/CAdvOtokogiMeter.h`
**読み込み元**: 共通 setting XML (`pApp->GetSettingFile()`) のルート `<otokogi>` セクション

## ルート `<otokogi>`

```xml
<otokogi>
    <base x="100" y="100" file="otokogi\base.png" gauge="otokogi\gauge.png"/>

    <sound on="se\on.ogg"
           off="se\off.ogg"
           enable="se\enable.ogg"
           disable="se\disable.ogg"
           over="se\over.ogg"
           click="se\click.ogg"
           up="se\up.ogg"
           down="se\down.ogg"/>

    <button01 on="otokogi\btn01_on.png" off="otokogi\btn01_off.png" x="120" y="200"/>
    <button02 on="otokogi\btn02_on.png" off="otokogi\btn02_off.png" x="120" y="260"/>
</otokogi>
```

## `<base>` — メーター背景・ゲージ

| 属性 | 型 | 説明 |
|---|---|---|
| `x`, `y` | int | 配置位置 |
| `file` | string | 背景画像 |
| `gauge` | string | ゲージ画像 |

## `<sound>` — 効果音

| 属性 | 用途 |
|---|---|
| `on` | ON 時 SE |
| `off` | OFF 時 SE |
| `enable` | 有効化 SE |
| `disable` | 無効化 SE |
| `over` | マウスオーバー SE |
| `click` | クリック SE |
| `up` | レベル上昇 SE |
| `down` | レベル下降 SE |

## `<button01>` / `<button02>` — 選択ボタン

| 属性 | 型 | 説明 |
|---|---|---|
| `on` | string | 選択時画像 |
| `off` | string | 非選択時画像 |
| `x`, `y` | int | 位置 |
