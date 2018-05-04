# Description
Decrement pointer
# Returns
Decremented foreign pointer
# Syntax
```PAWN
ForeignPointer:MEM_MACR_decrement_ptr(AnyPointer:pointer)
```
# Example
```PAWN
new arr[2], Pointer:pointer = MEM_UM_get_addr(arr[1]), ForeignPointer:prev_pointer = MEM_MACR_decrement_ptr(pointer);
```
