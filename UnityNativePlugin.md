# Unity native plugin 開発

## macOS

`.dylib` のライブラリは拡張子を `.bundle` に置換することでそのまま使用できる。

## iOS

`.m` や `.c` などのソースファイルを置くことで対応もできるが、ファイル数が多くなって煩雑。 `.a` の形で取り込むのが良い。

`Info.plist` の設定等はビルドスクリプトで自動対応できる。[対応例](https://github.com/keijiro/KlakNDI/blob/main/jp.keijiro.klak.ndi/Editor/PbxModifier.cs)。

## Apple silicon

`.bundle` を入れ替え後、例外が発生するようになることがある（原因不明）。下記の手順で回避できる模様。

- Editor を落としてから `.bundle` および `.bundle.meta` を一旦削除し、コピーし直してから Editor を起動。
- 上記の手順に加えて、一旦 Hub を落とすところまでやる。