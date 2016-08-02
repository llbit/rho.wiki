Rho has been using the BDWGC library for its allocation support, but BDWGC is not ideal for the allocation patterns in Rho. Typically Rho allocates many small objects, and needs to do many pointer lookups.

BDWGC does all its pointer lookups in a hash table. A custom allocator for Rho could take advantage of the fact that most objects are quite small, and store those objects in an arena for very fast pointer lookup.

Requirements:

* Identify pointers to allocated blocks (stack scanning).
* Iterate over allocated blocks (sweep phase in GC)

Goals:

* Efficient pointer identification.
* Efficient allocation of common sizes (48 byte objects are very common in scalar code).
* Reuse recently-freed blocks.

Future work:Make the allocator thread safe.
Align large blocks so that each block has a unique hash key.



