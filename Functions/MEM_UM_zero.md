# Description
Zero unmanaged memory
# Returns

# Syntax
```PAWN
UnmanagedPointer:MEM_UM_zero(UnmanagedPointer:pointer, size, index = 0)
```
# Example
```PAWN
new UnmanagedPointer:pointer = MEM_UM_new();
if (pointer)
{
	MEM_UM_zero(pointer, 1);
}
```
