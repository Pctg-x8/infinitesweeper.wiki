Peridot Archive(par)の仕様書(現時点でのドラフトバージョン)

- 内部はZip(なので普通にLhaplusとかでzipして拡張子を変えれば使える)
- AssetArchive: FromAsset
- `fn AssetArchive::get<A: FromAsset>(id: &str) -> Result<A, A::Error>`でアーカイブ内のアセットをロードできる
  - [*存在しない仕様*]`A::Error: From<IOError>`
- Archiverは作る
  - フォルダを読んでアーカイブファイルを吐く