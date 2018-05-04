# Description
Compute pointer
# Returns
Computed foreign pointer
# Syntax
```PAWN
ForeignPointer:MEM_MACR_comp_ptr(AnyPointer:pointer, index)
```
# Example
```PAWN
new arr[2], Pointer:pointer = MEM_UM_get_addr(arr[0]), ForeignPointer:next_pointer = MEM_MACR_comp_ptr(pointer, 1);
```
