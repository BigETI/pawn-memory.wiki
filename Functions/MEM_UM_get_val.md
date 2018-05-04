# Description
Get unmanaged value
# Returns
Unmanaged value if successful, otherwise `0`.
# Syntax
```PAWN
MEM_UM_get_val(AnyPointer:pointer, index = 0)
```
# Example
```PAWN
new UnmanagedPointer:pointer = MEM_UM_new_value(1);
if (pointer)
{
	printf("Value: %d", MEM_UM_get_val(pointer));
}
```
