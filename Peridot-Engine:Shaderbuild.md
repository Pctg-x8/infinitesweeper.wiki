## Shaderbuild/PVP(Peridot Vertex Processing pack)について

頂点入力情報(BindingsとAttributes)および頂点、フラグメントシェーダをまとめたものを一つのアセットにしています。  
これにより、不要なリンクエラーやそれに伴うメンテナンスコストを削減しています(Unityにも似たような仕組みがあるけどそれの真似+α)。

## Shaderbuildのビルド

`<project-root>/shaderbuild.ps1`を使うことでサブディレクトリ`peridot-shaderbuild`のリリースビルドを直接利用できます。

トライ&エラーをする場合はいちいちcdして行ったり来たりがめんどいので

```powershell
cd peridot-shaderbuild; cargo build --release; cd ..
./shaderbuild.ps1 ...
```

で回すと吉

## Peridot Vertex Processing packをゲームから使う

アセットとして組成可能なので

```rust
engine.load::<peridot_vertex_processing_pack::PvpContainer>("path.to.asset")
```

で呼び出しが可能です。

シェーダモジュールを準備する場合は、別途`peridot::PvpShaderModules`を生成することで準備ができます。

## Peridot Vertex Processing packの中身

(あとで)