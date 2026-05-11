# DVS (バイブボタン) XML

バイブボタン UI の見た目とボタンを定義します。

**実装**: `script/CAdvVibeButton.h`
**読み込み元**: 共通 setting XML (`pApp->GetSettingFile()`) のルート `<dvs>` セクション

## ルート `<dvs>`

```xml
<dvs>
    <sound on="se\dvs_on.ogg"
           off="se\dvs_off.ogg"
           enable="se\dvs_enable.ogg"
           disable="se\dvs_disable.ogg"
           over="se\over.ogg"
           click="se\click.ogg"/>

    <button01 on="dvs\btn01_on.png" off="dvs\btn01_off.png" x="120" y="200"/>
    <button02 on="dvs\btn02_on.png" off="dvs\btn02_off.png" x="120" y="260"/>
</dvs>
```

## `<sound>` — 効果音

| 属性 | 用途 |
|---|---|
| `on` | ON 時 SE |
| `off` | OFF 時 SE |
| `enable` | 有効化 SE |
| `disable` | 無効化 SE |
| `over` | マウスオーバー SE |
| `click` | クリック SE |

## `<button01>` / `<button02>` — 選択ボタン

| 属性 | 型 | 説明 |
|---|---|---|
| `on` | string | 選択時画像 |
| `off` | string | 非選択時画像 |
| `x`, `y` | int | 位置 |
