This new implementation is used because the other cache(ConcurrentTileCache) created behaves quite slower than the default Sun tile cache. 

In this work will be used a ConcurrentLinkedHashMap that gives the possibility to check the current memory usage every time is needed for providing a continue memory control on the cache. The availability of the current memory usage is fundamental in a limited size cache with entries having various dimensions like the JAI tiles. For avoiding that the JVM throws an OutOfMemoryError, a correct eviction policy must be set. The default ConcurrentLinkedHashMap eviction policy is based on a LRU algorithm for choosing which element to remove and so having more space. This policy is fulfilled using several buffered threads that  execute their work when a new write operation is requested or when the buffer-size is reached. 

This new Cache must be thread-safe and synchronized for being used, so every changes to the cache-state must be atomic. The cache state is composed by some fields:
* the Cache itself, which contains the tile to be requested.
* the memory capacity of the cache, that should be initialized before using the cache, but can be changed during the runtime.
* the memory threshold of the cache , that indicates the amount of memory to use(later could be removed).
* 
 