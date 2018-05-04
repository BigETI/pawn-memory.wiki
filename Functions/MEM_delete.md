# Description
Delete allocated memory
# Syntax
```PAWN
MEM_delete(Pointer:pointer)
```
#### Example
```PAWN
new Pointer:pointer = MEM_new_val(1);
MEM_delete(pointer);
pointer = MEM_NULLPTR;
```
