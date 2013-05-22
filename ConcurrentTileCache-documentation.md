The concurrent-tile-cache project is in the "nicola" branch. The project consists of 3 files:

* **ConcurrentTileCache.java** which contains a new java TileCache implementation using the features of Google Guava Cache.
* **CachedTileImpl.java** which contains a different implementation(from Sun) of the java interface CachedTile, used by the above cache.
* **ConcurrentCacheTest.java** which executes several test using both the default (Sun implementation) or the new cache. At the end of the test it shows the throughput for every test.

For testing the  2 caches you should set this parameters(or use the default):

* **concurrentOrDefault**: a boolean that permits to choose which cache you want to use. True means that ConcurrentTileCache is used. Default value is True.
*  **concurrencyLevel**: if you are using the ConcurrentTileCache you have to set the concurrency level of the cache. This parameter change the internal partition of the cache. It must be > 0. Default value is 4.
*  **memoryCacheCapacity**: this parameter set the cache memory capacity. Default value is 128 Mb.
*  **syntheticImage**: this boolean permits to choose if you want to use a synthetic image or not. By default the test uses a synthetic image.
*  **path**: this last parameter is used if the above boolean is false and indicates the real image path to use.

The test file starts his work setting the new tile cache and its concurrency level, if **concurrentOrDefault** is true, or leave the default cache. Then it sets the memory capacity of the cache and his parallelism(for the inner tile scheduler). After this, it initialize a new thread pool for executing the multiples requests of the test.
For having a bigger image, 2 scaling operation are then performed to the initial image. At this point the test enters in a cycle which for every iteration doubles the number of working threads. If it is at the first iteration a starting thread performs 1000 requests to the cache for having hotspot code compilation. After that, the test starts creating the threads and, using a CountDownLatch, wait that all finish their work. Then the througput is calculated as _total requests executed/sum of the thread computation time_.

The total request number changes in the cycle in this way:

* 100 request for 1 thread
* 200 request for 2 thread(100 request per thread)
* 400 request for 4 thread(100 request per thread)
* 400 request for 8 thread(50 request per thread)
* 400 request for 16 thread(25 request per thread)
* 400 request for 32 thread(about 13 request per thread)
* 400 request for 64 thread(about 6 request per thread)