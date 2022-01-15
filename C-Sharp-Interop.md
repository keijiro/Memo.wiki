C# の managed code と unmanaged code の連携について。

# 方針

- Managed - Unmanaged 間のやり取りには基本的に blittable 型を用いる。
  - 参照や配列を扱うこともできる。 Blittable 型であれば pinning によりコピーを避けることが可能。
- `bool` や `string` を用いる場合に non-blittable 型を用いることもある。
- 引数に参照／配列を用いる場合は明示的に `In`, `Out` 属性を与えること。この属性付けに実質的な効果があるとは限らないが、可読性の面から付けておいた方が良い。ただし `out` 修飾子を用いる場合は不要（`Out` 属性であることは自明なので）。
- マーシャリングを使って解決しようと思うと複雑になり過ぎる場合がある。そのような場合は `IntPtr` を使った手動でのデータのやり取りに切り替える。

# Blittable / Non-blittable

- `enum` はデフォルトで `int` であり blittable である。
  - `enum Foo : ushort` のようにすることもできる。
- `bool` は blittable ではない。
  - `MarshalAs` を使ってマーシャリングするか、 `uchar` などの型で置き換える必要がある。

# Marshaling

## 返値のマーシャリング

`[return: MarshalAs(..)]` のようにする。

例えば、１バイト bool 値を受け取る場合：

`[return: MarshalAs(UnmanagedType.U1)] static extern bool Foo();`

## Struct Layout

`struct` における `StructLayout` のデフォルト設定は `Sequential` なので、これを明示的に付与する必要は無い。

