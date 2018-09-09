Peridot Archive(par)の仕様書(現時点でのドラフトバージョン)

zipをベースとして、いくつか簡略化を施す

## ValueRepresentation

### `u64`/`u32`

リトルエンディアンで固定長(8byte/4byte)

### `usize`

usizeはいわゆるVariableInt(shaderbuildで定義はしてる)を使います

- 0xaxxxxxxx xが実効データでaが継続ビット
- 最上位ビット(0x80)が立っていれば、次のバイトに上位の7ビットが入っています
- そうでなければそのバイトの7ビットでデータはおしまいです

### `str`

文字列はいわゆるPascal Stringフォーマットを採用しています

- [長さ: usize] [バイト列...]
- 終端のnullは含まないものとします

## ファイルフォーマット

ファイル自体のシグネチャは`b"par "`

アセットエントリがいくつか続いたあと、実際の内容が記録されるようになっています

### アセットエントリ

```rust
#[repr(C)] pub struct AssetEntry<'f> {
  pub byte_length: u64, pub relative_offset: u64, pub id_ref: &'f str
}
```

複数あるので、全体としては`[エントリのバイト数: usize] [アセットエントリ...]`といった形をとる

## その他

- チェックサムがファイル先頭につく: CRC-32による(データ本体の)チェックサム
- 全体がlz4, deflate(zlib), zstd(-11)で圧縮されている場合がある
  - **圧縮済みバイト列は元データのヘッダを含まない**: 展開しても`b"par "`およびチェックサムは先頭に現れない
  - lz4: `b"parz"[展開後のサイズ: u64][チェックサム: u32][圧縮済みバイト列...]`
  - deflate(zlib): `b"pard"[展開後のサイズ: u64][チェックサム: u32][圧縮済みバイト列...]`
  - zstd(-11): `b"par1"[展開後のサイズ: u64][チェックサム: u32][圧縮済みバイト列...]`
  - `b"par "[チェックサム: u32][アセットエントリ...][アセットデータ...]`
- AssetArchive: FromAsset
- `fn AssetArchive::get<A: FromAsset>(id: &str) -> Result<A, A::Error>`でアーカイブ内のアセットをロードできる
  - [*存在しない仕様*]`A::Error: From<IOError>`

# Peridot Archiver

`usage>peridot-ar [inputfile/directory] [--output outfile] [--compress (lz4/zlib/zstd11)]`

- --outputを省略するとstdoutに出す
- inputfile/directoryは省略できない
- inputdirectoryが複数ある場合、その中身を圧縮するので中身がマージされる