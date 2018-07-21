# Peridot Engine 暫定ドキュメント

## プロジェクトフォルダ構成

* `/`: ルートフォルダ
  * `src/`: ゲームコード本体
    * `main.rs`: peridot-cradle-pc 現在はここに鎮座
  * `run.ps1`: PC/Linux向けビルドスクリプト
  * `peridot-cradle-android/`: Android向けCradle 構成的にはAndroid Studioで開けるもの
    * `peridot-cradle-android/`: ゲームコアをビルドするためのフォルダ
      * `src/lib.rs`: peridot-cradle-android本体 主に接合/コントロールコード
      * `build-android.ps1`: Android向けビルドスクリプト(ゲームコアのみ)
  * `assets/`: アセットデータ(デフォルトのアセットローダ参照先/apkに封入される)

## Build Your own App for Peridot the ...

[PC/Linux](PC-Linux向けビルド手順) | [Android](Android向けビルド手順)