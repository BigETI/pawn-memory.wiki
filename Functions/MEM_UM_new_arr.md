# Description
Allocate new unmanaged array. Delete with [MEM_UM_delete](MEM_UM_delete)
# Returns
Pointer of the allocated and unmanaged memory if successful, otherwise [MEM_NULLUMPTR](MEM_NULLUMPTR).
# Syntax
```PAWN
UnmanagedPointer:MEM_UM_new_arr(const arr[], arr_size = sizeof arr)
```
# Example
```PAWN
new arr[10] = { 100, ... }, UnmanagedPointer:pointer = MEM_UM_new_arr(arr);
if (pointer)
{
	// Successful
}
```
