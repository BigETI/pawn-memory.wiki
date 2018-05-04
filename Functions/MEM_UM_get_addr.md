# Description
Get pointer of variable
# Returns
Pointer 
# Syntax
```PAWN
ForeignPointer:MEM_UM_get_addr(&var)
```
# Example
```PAWN
new foo;
printf("Pointer of \"foo\": 0x%x", MEM_UM_get_addr(foo));
```
