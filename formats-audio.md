# 音声フォーマット

pix-studio が再生可能な音声ファイル形式を解説します。

**実装**: `vs2017/src/sound/CSound.cpp::Load()`
**根幹 API**: DxLib `LoadSoundMem()`

## 対応形式

| 拡張子 | 形式 | 推奨度 | 用途 | 備考 |
|---|---|---|---|---|
| `.ogg` | OGG Vorbis | ★★★ | BGM / Voice / SE | 圧縮 / ライセンスフリー |
| `.opus` | OPUS | ★★ | BGM / Voice / SE | 最新コーデック / 圧縮 |
| `.wav` | WAV (PCM) | ★★ | 短い SE / 重複再生 | 非圧縮 / 即時再生 |
| `.mp3` | MP3 | ★ | (DxLib 依存) | 互換のため |

> DxLib の `LoadSoundMem()` がサポートする形式が利用可能です。**OGG Vorbis を推奨**。

## 圧縮タイプの自動判定

ファイル拡張子により読み込み方式が変わります。

```cpp
if (filename.rfind(".ogg") != string::npos) {
    SetCreateSoundDataType(DX_SOUNDDATATYPE_MEMPRESS);  // 圧縮維持
}
else if (filename.rfind(".opus") != string::npos) {
    SetCreateSoundDataType(DX_SOUNDDATATYPE_MEMPRESS);  // 圧縮維持
}
else {
    SetCreateSoundDataType(DX_SOUNDDATATYPE_MEMNOPRESS); // 非圧縮展開
}
```

| 設定 | 動作 | 用途 |
|---|---|---|
| `DX_SOUNDDATATYPE_MEMPRESS` | メモリに圧縮形式のまま展開 | BGM など長時間音源 |
| `DX_SOUNDDATATYPE_MEMNOPRESS` | メモリに非圧縮展開 | 短い SE (高速再生) |

長い音源 (BGM、Voice) は OGG / OPUS を使ってメモリ使用量を抑えます。短く頻繁に再生する SE は WAV にすると展開オーバヘッドが無くなります。

## 3D サウンド

`Set3DPositionSoundMem()` で 3D 位置音響に対応します。スクリプトの `voice.position(file, x, y, z)` 経由で位置指定可能。

```cpp
SetCreate3DSoundFlag(TRUE);
nHandle = LoadSoundMem(filename.c_str());
Set3DPositionSoundMem(position, nHandle);
Set3DPresetReverbParamSoundMem(DX_REVERB_PRESET_ROOM, nHandle);
```

リバーブも `DX_REVERB_PRESET_ROOM` などプリセット対応。

## 音声カテゴリ別のスクリプト命令

| カテゴリ | 命令 | 推奨形式 |
|---|---|---|
| BGM | [`bgm.play(file, loopin, loopout)`](reference-sound-bgm) | OGG (ループポイント指定可) |
| 効果音 | [`se.play(slot, file, loop)`](reference-sound-se) | OGG / WAV |
| ボイス | [`voice.play(channel, file)`](reference-sound-voice) | OGG |
| 特殊 SE | [`se.h.play(slot, file, loop)`](reference-sound-se) | OGG |
| 背景 SE | `bgse(file)` / `bghse(file)` | OGG |
| 旧 SE | `se(file, slot, loop)` | OGG |

## BGM のループポイント

`bgm.play(file, loopin, loopout)` でループ開始・終了をサンプル単位で指定できます。

```
bgm.play("bgm\\theme.ogg", 88200, 1234567)
```

OGG Vorbis のメタデータタグでループポイントを埋め込むことも可能です (`LOOPSTART`, `LOOPLENGTH` 等)。

## 多重再生

同じ SE を複数同時に鳴らす場合は、異なる **スロット** を指定します。

```
se.play(0, "se\\door.ogg", 1)
se.play(1, "se\\door.ogg", 1)  // 別スロットで同時再生
```

スロット番号は 0〜15。

## ファイル配置の慣例

| 用途 | フォルダ | 例 |
|---|---|---|
| BGM | `bgm\` | `bgm\\theme.ogg` |
| 効果音 | `se\` | `se\\click.ogg` |
| H 用 SE | `se_h\` | `se_h\\moan.ogg` |
| ボイス | `voice\` | `voice\\ch01\\001.ogg` |
| ボイス (テスト) | `voice\test\` | `voice\\test\\ch01_test.ogg` |
| 背景 SE | `bgse\` | `bgse\\rain.ogg` |

## OGG ファイル作成のヒント

外部ツールでの OGG エンコード例 (FFmpeg):

```
ffmpeg -i input.wav -c:a libvorbis -q:a 5 output.ogg
```

- `-q:a 5` 程度で十分な音質 (BGM 用)
- `-q:a 3` でファイルサイズ重視 (Voice 用)
- サンプリングレートは元のまま (`-ar 44100` 等で指定可)

OPUS エンコード:

```
ffmpeg -i input.wav -c:a libopus -b:a 96k output.opus
```

## 音量制御

各カテゴリは独立した音量を持ちます (コンフィグで調整可)。

| カテゴリ | スクリプト命令 |
|---|---|
| マスター音量 | (コンフィグ) |
| BGM 音量 | `bgm.volume(volume)` |
| SE 音量 | `se.volume(slot, volume)` |
| H 用 SE 音量 | `se.h.volume(slot, volume)` |
| Voice 音量 | (コンフィグ + キャラ別) |
