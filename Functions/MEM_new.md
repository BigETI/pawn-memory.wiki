# Description
Allocate new memory. Delete with [MEM_delete](Functions/MEM_delete)
#### Returns
Pointer of the allocated memory if successful, otherwise [MEM_NULLPTR](Constants/MEM_NULLPTR).
#### Syntax
```PAWN
Pointer:MEM_new(cells = 1)
```
#### Example
```PAWN
new Pointer:pointer = MEM_new();
```
