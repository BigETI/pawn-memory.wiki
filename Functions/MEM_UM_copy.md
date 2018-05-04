# Description
Copy unmanaged memory
# Returns
Value of `dest` if successful, otherwise [MEM_NULLUMPTR](MEM_NULLUMPTR).
# Syntax
```PAWN
UnmanagedPointer:MEM_UM_copy(UnmanagedPointer:dest, AnyPointer:src, size, dest_index = 0, src_index = 0)
```
# Example
```PAWN
new UnmanagedPointer:src_pointer = MEM_UM_new_value(1);
if (src_pointer)
{
	new UnmanagedPointer:dest_pointer = MEM_UM_new();
	if (dest_pointer)
	{
		MEM_UM_copy(dest_pointer, src_pointer, 1);
	}
}
```
