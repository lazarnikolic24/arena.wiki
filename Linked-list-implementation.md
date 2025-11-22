To allow the use of arenas in contexts where an upper limit of needed memory can not be reasonably set, arenas can chain themselves into linked lists.  

When there isn't enough room in an arena for an allocation, a new arena is created with at least twice the size of the current one and big enough to fit the new allocation and is added to the end of the linked list. All the arenas in the linked list have a pointer to the next arena in the list as well as a pointer to the head of the list. All allocations are done on the head of the linked list.  

This implementation detail is abstracted away: when using arenas, you only work with the `Arena_ptr` returned by a call to `Arena_create`.