# Description
Get unmanaged array
# Returns
Pointer of the `arr` variable if successful, otherwise [MEM_NULLFEPTR](MEM_NULLFEPTR).
# Syntax
```PAWN
ForeignPointer:MEM_UM_get_arr(AnyPointer:pointer, index = 0, arr[], arr_size = sizeof arr)
```
# Example
```PAWN
new arr[10] = { 100, ... }, UnmanagedPointer:pointer = MEM_UM_new_arr(arr), another_arr[sizeof arr];
if (pointer)
{
	MEM_UM_get_arr(pointer, _, another_arr);
}
```
