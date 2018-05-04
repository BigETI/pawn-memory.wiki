# Description
Allocate new zeroed unmanaged memory. Delete with [MEM_UM_delete](MEM_UM_delete)
# Returns
Pointer of the allocated and unmanaged memory if successful, otherwise [MEM_NULLUMPTR](MEM_NULLUMPTR).
# Syntax
```PAWN
UnmanagedPointer:MEM_UM_new_zero(cells = 1)
```
# Example
```PAWN
new UnmanagedPointer:pointer = MEM_UM_new_zero();
if (pointer)
{
	// Successful
}
```
