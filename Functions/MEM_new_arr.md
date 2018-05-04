# Description
Allocate new array. Delete with [MEM_delete](MEM_delete)
# Returns
Pointer of the allocated memory if successful, otherwise [MEM_NULLPTR](MEM_NULLPTR).
# Syntax
```PAWN
Pointer:MEM_new_arr(const arr[], arr_size = sizeof arr)
```
# Example
```PAWN
new arr[10] = { 100, ... }, Pointer:pointer = MEM_new_arr(arr);
```
