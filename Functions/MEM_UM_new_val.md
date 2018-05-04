# Description
Allocate new unmanaged value. Delete with [MEM_UM_delete](MEM_UM_delete)
# Returns
Pointer of the allocated and unmanaged memory if successful, otherwise [MEM_NULLUMPTR](MEM_NULLUMPTR).
# Syntax
```PAWN
UnmanagedPointer:MEM_UM_new_val(value)
```
# Example
```PAWN
new UnmanagedPointer:pointer = MEM_UM_new_val(1);
if (pointer)
{
	// Successful
}
```
