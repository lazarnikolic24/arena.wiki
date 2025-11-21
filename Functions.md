**Arena_ptr Arena_create(size_t size);**  
Creates and returns an arena, with `size` bytes.  
On error, returns NULL.  
  
**void Arena_destroy(Arena_ptr arena);**  
Frees all memory associated with an arena.  
Pointers allocated in the arena become invalid.  
  
**void\* Arena_alloc(Arena_ptr arena, size_t size);**  
Equivalent to `malloc`, it returns a pointer to a block of memory `size` bytes long.  
On error, returns NULL.  

**void\* Arena_alloc_aligned(Arena_ptr arena, size_t size, size_t align);**  
If `align == 0`, 