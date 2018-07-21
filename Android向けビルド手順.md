## 1. コアモジュールのビルド

- `/peridot-cradle-android/peridot-cradle-android`がコアモジュールのビルド用ディレクトリ  
  ここの中で`build-android.ps1`を実行する。  
  - ルートフォルダのsrc以下のゲームコードをコピーしてきて、NativeActivityで使えるsoファイルをビルドしてくれる
- ビルドが毎回全部走るのと、コケたかどうかがちょっと分かりづらいかもなので要注意

## 2. apkの作成

### GUI

1. Android Studioを立ち上げる
2. 暫く待つ
3. Run>Run 'app'を選択して実行(端末デバッグまたはエミュレータデバッグができる)

### CUI

/peridot-cradle-android内で

```powershell
# apkビルド
./gradlew assembleDebug
# 生成されたapkのインストール
adb install app/build/outputs/apk/debug/app-debug.apk
# NativeActivityをlaunch
adb shell am start -n com.cterm2.infinitesweeper/android.app.NativeActivity
```

