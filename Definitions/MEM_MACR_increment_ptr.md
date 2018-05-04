# Description
Increment pointer
# Returns
Incremented foreign pointer
# Syntax
```PAWN
ForeignPointer:MEM_MACR_increment_ptr(AnyPointer:pointer)
```
# Example
```PAWN
new arr[2], Pointer:pointer = MEM_UM_get_addr(arr[0]), ForeignPointer:next_pointer = MEM_MACR_increment_ptr(pointer);
```
