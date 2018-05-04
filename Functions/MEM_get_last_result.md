# Description
Get last result
# Returns
Last result. See [EMemoryResult](EMemoryResult) for more information
# Syntax
```PAWN
EMemoryResult:MEM_get_last_result()
```
# Example
```PAWN
new Pointer:pointer = MEM_new();
printf("Last result: %d", MEM_get_last_result());
```
