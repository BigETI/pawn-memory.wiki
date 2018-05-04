# Description
Copy memory
# Returns
Value of `dest` if successful, otherwise [MEM_NULLPTR](MEM_NULLPTR).
# Syntax
```PAWN
Pointer:MEM_copy(Pointer:dest, Pointer:src, size, dest_index = 0, src_index = 0)
```
# Example
```PAWN
new Pointer:src_pointer = MEM_new_value(1), Pointer:dest_pointer = MEM_new();
MEM_copy(dest_pointer, src_pointer, MEM_get_size(dest_pointer));
```
