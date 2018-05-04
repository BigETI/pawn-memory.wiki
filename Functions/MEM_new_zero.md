# Description
Allocate new zeroed memory. Delete with [MEM_delete](MEM_delete)
# Returns
Pointer of the allocated memory if successful, otherwise [MEM_NULLPTR](MEM_NULLPTR).
# Syntax
```PAWN
Pointer:MEM_new_zero(cells = 1)
```
# Example
```PAWN
new Pointer:pointer = MEM_new_zero();
```
