# Description
Allocate new value. Delete with [MEM_delete](MEM_delete)
# Returns
Pointer of the allocated memory if successful, otherwise [MEM_NULLPTR](MEM_NULLPTR).
# Syntax
```PAWN
Pointer:MEM_new_val(value)
```
#### Example
```PAWN
new Pointer:pointer = Pointer:MEM_new_val(1);
```
