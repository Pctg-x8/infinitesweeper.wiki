Peridot Archive(par)の仕様書(現時点でのドラフトバージョン)

- 内部はZip(なので普通にLhaplusとかでzipして拡張子を変えれば使える)
- アセット検索時の構文変更
  - `asset_path := ` `ident (. ident)*` -> `asset_ident (. asset_ident)*`
  - `asset_ident := ident / '[' asset_path ']'`
  - つまり、[]でくくるとアーカイブ参照となる
  - 自動判別にしてもいいけど、アーカイブ利用は意図的になるだろうし速度落ちそうなのでナシで(あとで復活する可能性はある)
- Archiverは作る
  - フォルダを読んでアーカイブファイルを吐く