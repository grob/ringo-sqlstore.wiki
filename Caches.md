### Object cache

SQLstore features an object cache to avoid issuing multiple SQL statements for the same objects. The object cache is an LRU (least recently used) cache which has a default size of 1000 objects. Every object retrieved, be it when resolving an object mapping, populating a collection or when manually querying using `query()`, is put into this cache.

You can tune the cache size by passing an object to the store constructor:

    var store = new Store({
        "url": "jdbc:h2:mem:test",
        "driver": "org.h2.Driver"
    }, {
        "cacheSize": 2000
    });

To disable the cache set `cacheSize` to zero.


### Query cache

For improved performance all queries, regardless whether specified in mapping definitions or in `store.query(…)` calls, are parsed only once and put into a query cache. By default this cache has a capacity of 1000 queries, which can be overridden by specifying `queryCacheSize` in the options object passed as second argument to the store constructor:

    var store = new Store({
        "url": "jdbc:h2:mem:test",
        "driver": "org.h2.Driver"
    }, {
        "queryCacheSize": 10000
    });
