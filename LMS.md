# Symbols
## LMS Impl
### Memory management
```c
void* LMSi_Malloc(size_t size);
```
Allocates memory for various LMS structs.\

```c
void LMSi_Free(void* ptr);
```
Frees memory for various LMS structs.

```c
void LMS_SetMemFuncs(LMS_AllocFuncPtr alloc_ptr, LMS_FreeFuncPtr free_ptr);
```
Sets the functions used for malloc and free.

```c
s32 LMSi_MemCmp(const void* ptr1, const void* ptr2, s32 size);
```
Compares the memory of various LMS structs.

```c
s32 LMSi_MemCopy(const void* ptr1, const void* ptr2, s32 size);
```
Copies the memory of various LMS structs.