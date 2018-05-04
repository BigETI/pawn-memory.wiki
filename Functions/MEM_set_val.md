# Description
Set value
# Returns
Value of `value` if successful, otherwise `0`.
# Syntax
```PAWN
MEM_set_val(Pointer:pointer, index = 0, value)
```
#### Example
```PAWN
new Pointer:pointer = MEM_new();
MEM_set_val(pointer, _, 1);
```
