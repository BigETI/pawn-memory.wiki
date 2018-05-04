# Description
Get array
# Returns
Pointer to the `arr` variable if successful, otherwise [MEM_NULLFEPTR](MEM_NULLFEPTR).
# Syntax
```PAWN
ForeignPointer:MEM_get_arr(Pointer:pointer, index = 0, arr[], arr_size = sizeof arr)
```
# Example
```PAWN
new arr[10] = { 100, ... }, Pointer:pointer = MEM_new_arr(arr), another_arr[sizeof arr];
MEM_get_arr(pointer, _, another_arr);
```
