C# の managed code と unmanaged code の連携について。

# Marshaling

## Unmanaged から bool を返す

bool 型が byte あるならば：

`[return: MarshalAs(UnmanagedType.U1)]`