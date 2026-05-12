# ダイアログ XML

セーブ・ロード・終了などのシステム確認ダイアログ画像と多言語テキストを定義します。

> このページは **ダイアログ画面の設定 XML** について解説します。スクリプト本文中で使うインライン XML タグ (例: `<quicksave x=... y=... file=...>`) は [ダイアログ](reference-dialog) ページを参照してください。

主に以下の 3 種類の XML を使用します。

| ファイル | 内容 |
|---|---|
| `pix\dialog\config.xml` | 共通効果音・多言語ボタンテキスト |
| `pix\dialog\language.xml` | 多言語テキスト辞書 |
| `pix\dialog\style.xml` | ImGui スタイル ([ImGui スタイル XML](xml-imgui-style)) |
| `pix\dialog\<lang>\dialog.xml` | グラフィックダイアログのレイアウト |

## `config.xml` — 共通設定

**実装**: `config/CDialogManager.cpp`

### ルート `<config>`

```xml
<config>
    <sound over="se\over.ogg"
           click="se\click.ogg"
           cancel="se\cancel.ogg"
           ok="se\ok.ogg"
           open="se\open.ogg"
           close="se\close.ogg"/>
    <text>
        <save>
            <jpn>セーブしますか？</jpn>
            <eng>Save?</eng>
        </save>
        <load>
            <jpn>ロードしますか？</jpn>
            <eng>Load?</eng>
        </load>
        <!-- ... 以下のタグが利用可能 -->
    </text>
</config>
```

### `<sound>` — システム効果音

| 属性 | 用途 |
|---|---|
| `over` | マウスオーバー |
| `click` | クリック |
| `cancel` | キャンセル |
| `ok` | OK 確定 |
| `open` | ダイアログ表示 |
| `close` | ダイアログ非表示 |

### `<text>` — 多言語テキスト辞書

各種ダイアログのテキストを多言語で登録します。タグ名は以下が利用可能:

`<save>` `<load>` `<delete>` `<overwrite>` `<exit>` `<returnTitle>` `<language>` `<initializeSettings>` `<initlizeGameflag>` `<initializeDialogSettings>` `<saveComment>` `<quickload>` `<quicksave>` `<backlogjump>` `<sceneExit>` `<sceneSkip>` `<storySelect>` `<dataSelect>` `<downloadError>` `<yes>` `<no>` `<ok>` `<cancel>` `<retry>` `<dontask>` 等

各タグの中に多言語子要素 `<jpn>` `<eng>` `<sc>` `<tc>` を入れます。

## `language.xml` — 多言語テキスト辞書 (ID 索引)

### ルート `<dialog>`

```xml
<dialog>
    <language>
        <text id="save_confirm">
            <jpn>このスロットにセーブしますか？</jpn>
            <eng>Save to this slot?</eng>
            <sc>是否保存到此存档？</sc>
            <tc>是否儲存至此存檔？</tc>
        </text>
        <text id="load_confirm">
            <jpn>ロードしますか？</jpn>
            <eng>Load?</eng>
        </text>
        <!-- ... -->
    </language>
</dialog>
```

各 `<text id="...">` で多言語テキストを ID 索引で登録します。

## グラフィックダイアログ XML (ダイアログレイアウト)

**実装**: `config/CDialogManager.cpp::SetupGraphicDialog(category)`

各種ダイアログのベース画像と Yes/No/Close ボタンの位置・画像を定義します。

### 比較例 (画像ダイアログ vs システム自動生成)

![ダイアログサンプル比較](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/05/sample.png)

### ダイアログ背景の素材例

| 用途 | 素材 |
|---|---|
| セーブ確認 | ![セーブ](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/05/dialog_save.png) |
| ロード確認 | ![ロード](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/05/dialog_load.png) |
| タイトル復帰 | ![タイトル](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/05/dialog_title.png) |
| セーブ上書き | ![上書き](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/05/dialog_saveupdate.png) |
| セーブ削除 | ![削除](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/05/dialog_savedelete.png) |
| ゲーム終了 | ![終了](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/05/dialog_quit.png) |

### Yes / No ボタン素材例

| ボタン | 通常 | マウスオーバー |
|---|---|---|
| Yes | ![Yes 通常](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/05/button_yes.png) | ![Yes Over](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/05/button_yes_over.png) |
| No | ![No 通常](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/05/button_no.png) | ![No Over](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/05/button_no_over.png) |

### 確認チェックボックス素材例

| 通常 | ホバー | チェック済み |
|---|---|---|
| ![チェック通常](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/05/kakunin.png) | ![チェックホバー](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/05/kakunin_over.png) | ![チェック済み](https://wirehead.jp/pixdev/wp-content/uploads/sites/5/2018/05/kakunin_check.png) |

### ルート `<dialog>`

各カテゴリごとに同形の構造を持ちます:

```xml
<dialog>
    <save x="640" y="360" file="dialog\save.png">
        <yes x="540" y="450" normal="dialog\yes.png" over="dialog\yes_over.png"/>
        <no x="740" y="450" normal="dialog\no.png" over="dialog\no_over.png"/>
        <close x="850" y="280" normal="dialog\close.png" over="dialog\close_over.png"/>
    </save>
    <load x="640" y="360" file="dialog\load.png">
        ...
    </load>
    <!-- 以下同様に各カテゴリ -->
</dialog>
```

### カテゴリ一覧

`<save>` / `<quicksave>` / `<load>` / `<quickload>` / `<overwrite>` / `<delete>` / `<exit>` / `<title>` / `<initialize>` / `<initializegame>` / `<dialogconform>` / `<savecomment>` / `<backlogjump>` / `<exitscene>` / `<storyselect>` / `<sceneskip>` / `<textinput>` / `<dataselect>` / `<downloadError>` / `<language>`

### 各カテゴリの属性

| 属性 | 型 | 説明 |
|---|---|---|
| `x` | int | ダイアログ X 座標 |
| `y` | int | ダイアログ Y 座標 |
| `file` | string | 背景画像 |

### `<yes>` / `<no>` / `<close>`

| 属性 | 型 | 説明 |
|---|---|---|
| `x` | int | ボタン X |
| `y` | int | ボタン Y |
| `normal` | string | 通常時画像 |
| `over` | string | ホバー時画像 |
