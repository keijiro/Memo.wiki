# WSL 上で Windows 向けにクロスコンパイル

まず Rust のインストール。公式アプローチで。

```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

`x86_64-pc-windows-gnu` ターゲットと mingw のインストールを行う。

```
rustup target add x86_64-pc-windows-gnu
sudo apt install gcc-mingw-w64-x86-64
```

あとは好きなプロジェクトを `x86_64-pc-windows-gnu` ターゲットでビルドするだけで良い。

```
cargo build --target=x86_64-pc-windows-gnu
```

# Unity のネイティブプラグインに使う

実装のパターンを UnityRustTestbed プロジェクトに集約してある。

https://github.com/keijiro/UnityRustTestbed

注意点としては、 crate-type として `dylib` ではなく `cdylib` を用いること。

## 関数シグネチャ

マングリングを避けるために `#[no_mangle]` を与えること。また、システム ABI を用いるために `extern "C"` で修飾する必要があるとされている（多くの場合これを付けなくても通ってしまうが）。

## 構造体レイアウト

https://doc.rust-lang.org/reference/type-layout.html#representations

デフォルトのレイアウトは不定。勝手に並べ替えが行われる。 C# Interop などで使うには `#[repr(C)]` が必須。