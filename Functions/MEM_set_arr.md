# Description
Set array
# Returns
Pointer of the `arr` variable if successful, otherwise [MEM_NULLFEPTR](MEM_NULLFEPTR).
# Syntax
```PAWN
ForeignPointer:MEM_set_arr(Pointer:pointer, index = 0, const arr[], arr_size = sizeof arr)
```
# Example
```PAWN
new arr[10] = { 100, ... }, Pointer:pointer = MEM_new(sizeof arr);
MEM_set_arr(pointer, _, arr);
```
