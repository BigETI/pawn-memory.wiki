# Description
Is valid pointer
# Returns
`true` if valid, otherwise `false`.
# Syntax
```PAWN
bool:MEM_is_valid_ptr(Pointer:pointer)
```
# Example
```PAWN
new Pointer:pointer = MEM_new_val(1);
printf("\"pointer\" is %s", (MEM_is_valid_ptr(pointer) ? ("valid") : ("not valid")));
```
