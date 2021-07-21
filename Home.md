### Loading Cache
User need not explicitly call the put method to add data to cache. A LoadingCache is a Cache built with an attached CacheLoader. Creating a CacheLoader is typically as easy as implementing the method V load(K key) throws Exception. 

## Guava Cache
https://github.com/google/guava/wiki/CachesExplained

## Caffine Cache
- https://github.com/ben-manes/caffeine
- Guava blocks during loading when a key is not present in the cache.
- Caffeine library is a rewrite of Guava’s cache that uses a Guava-inspired API that returns CompletableFutures, allowing asynchronous automatic loading of entries into a cache.