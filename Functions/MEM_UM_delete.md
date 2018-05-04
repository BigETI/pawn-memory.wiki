# Description
Delete unmanaged memory
# Syntax
```PAWN
MEM_UM_delete(UnmanagedPointer:pointer)
```
# Example
```PAWN
new Pointer:pointer = MEM_UM_new();
if (pointer)
{
	MEM_UM_delete(pointer);
}
```
