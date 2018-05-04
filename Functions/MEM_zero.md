# Description
Zero memory
#### Returns
Value of `pointer` if successful, otherwise [MEM_NULLPTR](MEM_NULLPTR).
#### Syntax
```PAWN
Pointer:MEM_zero(Pointer:pointer, size, index = 0)
```
#### Example
```PAWN
new Pointer:pointer = MEM_new();
MEM_zero(pointer, MEM_get_size(pointer));
```
