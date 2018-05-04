# Description
Clone memory. Delete with [MEM_delete](MEM_delete)
# Returns
Pointer of the allocated memory if successful, otherwise [MEM_NULLPTR](MEM_NULLPTR).
# Syntax
```PAWN
Pointer:MEM_clone(Pointer:pointer)
```
# Example
```PAWN
new Pointer:pointer = MEM_new_value(1), Pointer:clone = MEM_clone(pointer);
```
