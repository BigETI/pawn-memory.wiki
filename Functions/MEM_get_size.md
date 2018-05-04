# Description
Get size
# Returns
Size of the allocated data in cells if valid, otherwise `0`.
# Syntax
```PAWN
MEM_get_size(Pointer:pointer)
```
# Example
```PAWN
new Pointer:pointer = MEM_new_val(1);
printf("Size of \"pointer\" is %d", MEM_get_size(pointer));
```
