# ボイス XML

キャラクターボイスの一覧 (テスト再生ファイル・多言語名・説明) を定義します。コンフィグ画面のボイステストや、ボイスのチャネル別音量設定で参照されます。

**実装**: `system/CDefaultSettings.cpp::loadVoiceSettings()`
**読み込み元**: `pix\system\voice.xml` (`pix.xml` の `<voice file="..."/>` 参照)

## ルート `<voice>`

```xml
<voice>
    <charactervoice>
        <voice00>
            <voice testfile="voice\test\ch01_test.ogg"/>
            <jpn name="ヒロインA" desc="メインヒロイン"/>
            <eng name="Heroine A" desc="Main heroine"/>
        </voice00>
        <voice01>
            <voice testfile="voice\test\ch02_test.ogg"/>
            <jpn name="ヒロインB" desc="サブヒロイン"/>
            <eng name="Heroine B" desc="Sub heroine"/>
        </voice01>
        <!-- voice00..voice(CHARACTERVOICE_MAX-1) まで定義 -->
    </charactervoice>
</voice>
```

## 構造

### `<charactervoice>`

キャラクター別ボイスの定義をまとめます。

### `<voiceNN>` — 各キャラのエントリ

タグ名は `voice00`、`voice01`、…、`voice` + 2 桁ゼロパディング数字。最大数は `CHARACTERVOICE_MAX` です。

子要素:

#### `<voice testfile="...">`

| 属性 | 型 | 説明 |
|---|---|---|
| `testfile` | string | コンフィグ画面でのテスト再生ファイル |

#### `<jpn name="..." desc="...">` / `<eng name="..." desc="...">` (および他言語)

多言語の名前と説明:

| 属性 | 型 | 説明 |
|---|---|---|
| `name` | string | キャラ名 |
| `desc` | string | 説明 |

`<sc>` (簡体中文) / `<tc>` (繁体中文) なども同様に追加可能です。
