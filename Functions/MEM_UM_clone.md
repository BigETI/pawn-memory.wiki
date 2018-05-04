# Description
Clone unmanaged memory. Delete with [MEM_UM_delete](MEM_UM_delete)
# Returns
Pointer of the allocated and unmanaged memory if successful, otherwise [MEM_NULLUMPTR](MEM_NULLUMPTR).
# Syntax
```PAWN
UnmanagedPointer:MEM_UM_clone(AnyPointer:pointer, index = 0, cells)
```
# Example
```PAWN
new UnmanagedPointer:pointer = MEM_UM_new_value(1);
if (pointer)
{
	new UnmanagedPointer:clone = MEM_UM_clone(pointer);
	if (clone)
	{
		// Successful
	}
}
```
