# Description
Set unmanaged array
# Returns
Pointer of the `arr` variable if successful, otherwise [MEM_NULLFEPTR](MEM_NULLFEPTR).
# Syntax
```PAWN
ForeignPointer:MEM_UM_set_arr(UnmanagedPointer:pointer, index = 0, const arr[], arr_size = sizeof arr)
```
# Example
```PAWN
new arr[10] = { 100, ... }, UnmanagedPointer:pointer = MEM_UM_new(sizeof arr);
if (pointer)
{
	MEM_UM_set_arr(pointer, _, arr);
}
```
