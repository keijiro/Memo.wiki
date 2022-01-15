C# の managed code と unmanaged code の連携について。

# Marshaling

## Unmanaged から bool を返す

bool 型が byte あるならば、メソッドに `MarshalAs(UnmanagedType.U1)` を付けて受け取る。

`[DllImport("foo")] [return: MarshalAs(UnmanagedType.U1)] static extern bool bar();`