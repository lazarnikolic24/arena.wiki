### Arena_ptr Arena_create(size_t size);
Creates and returns an arena, with an initial block size of `size` bytes. Note that you may allocate more memory in the arena than specified by `size`.  
On error, returns NULL.  
  
### void Arena_destroy(Arena_ptr arena);
Frees all memory associated with an arena.  
Pointers allocated in the arena become invalid.  
  
### void\* Arena_alloc(Arena_ptr arena, size_t size);
Allocates `size` bytes and returns a pointer to the allocated memory.    
Equivalent to calling `Arena_alloc_aligned` with `align` as 0  
On error, returns NULL.  

### void\* Arena_alloc_aligned(Arena_ptr arena, size_t size, size_t align);
Allocates `size` bytes aligned to `align` bytes and returns a pointer to the allocated memory.  
If `align` is 0, the memory is aligned to 16 bytes if the macro `_LP64` is defined. Otherwise, the memory is aligned to 8 bytes.  
_See "A note on memory alignment" in the README_  
On error, returns NULL.  

### void\* Arena_grow(Arena_ptr arena, void\* data, size_t amount);
Grows the most recent allocation, pointed to by `data`, by `amount` bytes.  
`data` must be the pointer returned by the most recent call to `Arena_alloc`, `Arena_alloc_aligned` or `Arena_grow_move`. 
If it is not, `exit(EXIT_FAILURE)` is called.  
This function will never move the data pointed to by `data` and thus will fail if there is not enough memory to grow the allocation in-place.
Returns a pointer to `data`.  
On error, returns NULL.  

### void\* Arena_grow_move(Arena_ptr arena, void\* data, size_t amount);
Grows the most recent allocation, pointed to by `data`, by `amount` bytes.  
`data` must be the pointer returned by the most recent call to `Arena_alloc`, `Arena_alloc_aligned` or `Arena_grow_move`. 
If it is not, `exit(EXIT_FAILURE)` is called.  
If there is not enough space to grow the allocation in-place, this function will copy the data pointed to by `data` into a new allocation and return a pointer to it. Note that the old allocation pointed to by `data` is still valid after the move.  
Returns a pointer to `data` if data was not moved, otherwise returns a pointer to the allocated memory.  
On error, returns NULL.  

### void Arena_flush(Arena_ptr arena);
Flushes\* all allocations from arena, so it can be reused without having to destroy it and create a new one.  
Pointers to memory in the arena become invalid.  
*\*In the current implementation, only the head node of the linked list of arenas is flushed. This is not something you need to think about.*   

### void Arena_print(Arena_ptr arena);
Pretty-print the contents of the memory in the arena.  