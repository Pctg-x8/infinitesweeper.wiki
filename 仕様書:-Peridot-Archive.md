Peridot Archive(par)の仕様書(現時点でのドラフトバージョン)

zipをベースとして、いくつか簡略化を施す

## ValueRepresentation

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

シグネチャはb"par "

### アセットエントリ

```rust
#[repr(C)] pub struct AssetEntry<'f> {
  pub id_ref: &'f str, pub byte_length: usize
}
```

## その他

- 内部はZip(なので普通にLhaplusとかでzipして拡張子を変えれば使える)
- AssetArchive: FromAsset
- `fn AssetArchive::get<A: FromAsset>(id: &str) -> Result<A, A::Error>`でアーカイブ内のアセットをロードできる
  - [*存在しない仕様*]`A::Error: From<IOError>`
- Archiverは作る
  - フォルダを読んでアーカイブファイルを吐く