# Description
A method to traverse through allocated memory
# Syntax
```PAWN
MEM_foreach(index : Pointer:pointer)
```
# Example
```PAWN
new arr[10] = { 100, ... }, Pointer:pointer = MEM_new_arr(arr);
MEM_foreach(index : pointer)
{
	printf("Value at index %d: %d", index, MEM_get_val(pointer, index));
}
```
