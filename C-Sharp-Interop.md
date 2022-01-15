C# の managed code と unmanaged code の連携について。

# Blittable / Non-blittable

- `enum` はデフォルトで `int` であり blittable である。
  - `enum Foo : ushort` のようにすることもできる。
- `bool` は blittable ではない。
  - `MarshalAs` を使ってマーシャリングするか、 `uchar` などの型で置き換える必要がある。

# Marshaling

## Unmanaged から bool を返す

bool 型が byte あるならば、メソッドに `MarshalAs(UnmanagedType.U1)` を付けて受け取る。

`[DllImport("foo")] [return: MarshalAs(UnmanagedType.U1)] static extern bool bar();`

## `StructLayout`

`struct` における `StructLayout` のデフォルト設定は `Sequential` なので、これを明示的に付与する必要は無い。

## 配列のやり取り

関数の引数については下記ページを参照。

https://docs.microsoft.com/en-us/dotnet/framework/interop/marshaling-different-types-of-arrays

個人的な基準としては、単純型ないしは blittable な値型の配列であれば、この仕組みを用いてやり取りするのはアリと考えている。なお、その場合 `In`, `Out` 属性の付与を考慮すること。

返値に配列を使うことは考えない方が良い。複雑過ぎて、そもそも出来るのかどうかもよく分からない。

# 個人的方針

- Managed - Unmanaged 間のやり取りには基本的に blittable 型を用いる。
 - 参照や配列を扱うこともできる。 Blittable 型であれば pinning によりコピーを避けることが可能。
- `bool` や `string` を用いる場合に non-blittable 型を用いることもある。

引数に参照／配列を用いる場合は明示的に `In`, `Out` 属性を与えること。この属性付けに実質的な効果があるとは限らないが、可読性の面から付けておいた方が良い。ただし `out` 修飾子を用いる場合は不要（`Out` 属性であることは自明なので）。