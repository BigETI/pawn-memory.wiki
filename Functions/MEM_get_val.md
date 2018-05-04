# Description
Get value
# Returns
Value in that allocated memory if valid, otherwise `0`.
# Syntax
```PAWN
MEM_get_val(Pointer:pointer, index = 0)
```
# Example
```PAWN
new Pointer:pointer = MEM_new_val(1);
printf("Value: %d", MEM_get_val(pointer));
```
