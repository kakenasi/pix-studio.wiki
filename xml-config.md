# システムコンフィグ XML

`pix\systemConfig\config.xml` を中心にしたシステムコンフィグ画面の設定です。

**実装**: `config/CSystemConfig.cpp`

## 画面例

ImGui ベースの SYSTEM CONFIG (推奨。タッチ・ゲームパッド対応):

| メインビュー | サウンド設定 | ボイス設定 |
|---|---|---|
| ![SystemConfig 1](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/08/2018-08-27.png) | ![SystemConfig 2](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/08/2018-08-27-1.png) | ![SystemConfig 3](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/08/2018-08-27-2.png) |

| 追加ビュー1 | 追加ビュー2 | 旧コンフィグサンプル |
|---|---|---|
| ![SystemConfig 4](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/08/2018-08-27-3.png) | ![SystemConfig 5](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/08/2018-08-27-4.png) | ![旧コンフィグ](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/08/2017-07-06-1.png) |

3 つの XML から構成されます:

| ファイル | 用途 |
|---|---|
| `pix\systemConfig\config.xml` | 効果音・サムネサイズ等 |
| `pix\systemConfig\language.xml` | 多言語テキスト辞書 |
| `pix\systemConfig\style.xml` | ImGui スタイル ([ImGui スタイル XML](xml-imgui-style)) |

## config.xml

### ルート `<config>`

```xml
<config>
    <sound over="se\over.ogg"
           click="se\click.ogg"
           cancel="se\cancel.ogg"
           open="se\open.ogg"
           close="se\close.ogg"
           setest="se\test.ogg"
           ok="se\ok.ogg"
           hsetest="se\hsetest.ogg"
           voicetest="voice\test.ogg"/>
    <thumbnail width="240" height="135"/>
</config>
```

### `<sound>` 属性

| 属性 | 用途 |
|---|---|
| `over` | マウスオーバー SE |
| `click` | クリック SE |
| `cancel` | キャンセル SE |
| `open` | パネル開く SE |
| `close` | パネル閉じる SE |
| `setest` | SE テスト再生 |
| `ok` | OK 確定 |
| `hsetest` | H 用 SE テスト |
| `voicetest` | ボイステスト |

### `<thumbnail>` — セーブサムネサイズ

| 属性 | 型 | 説明 |
|---|---|---|
| `width` | int | 幅 (既定 240) |
| `height` | int | 高さ (既定 135) |

## language.xml

### ルート `<systemconfig>`

```xml
<systemconfig>
    <language>
        <text id="masterVolume">
            <jpn>マスター音量</jpn>
            <eng>Master Volume</eng>
            <sc>主音量</sc>
            <tc>主音量</tc>
            <desc>
                <jpn>全体の音量を調整します</jpn>
                <eng>Adjusts the overall volume</eng>
            </desc>
        </text>
        <!-- ... -->
    </language>
</systemconfig>
```

各 `<text id="...">` 内に多言語タグ `<jpn>` `<eng>` `<sc>` `<tc>` と、入れ子の `<desc>` (説明文) を持ちます。

## BGM 設定

`<bgmmode>` ルートで定義されます ([BGM モード XML](xml-bgmmode) を参照)。
