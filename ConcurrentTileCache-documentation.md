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

