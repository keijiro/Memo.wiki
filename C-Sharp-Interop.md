C# の managed code と unmanaged code の連携について。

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

