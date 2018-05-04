# Description
Set unmanaged value
# Returns
Value from `value` if successful, otherwise `0`.
# Syntax
```PAWN
MEM_UM_set_val(UnmanagedPointer:pointer, index = 0, value)
```
# Example
```PAWN
new UnmanagedPointer:pointer = MEM_UM_new();
if (pointer)
{
	MEM_UM_set_val(pointer, _, 1);
}
```
