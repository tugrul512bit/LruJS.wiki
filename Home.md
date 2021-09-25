Welcome to the LruJS wiki!

The type of cache in this project is passive. It loads necessary values into cache passively when needed in a get or getMultiple method. It works as LRU (an approximation actually, "second-chance" 2-hand version). 

The "data loading from backing-store" algorithm is given by user in cache declaration part like this:

```JavaScript
let cache = new Lru(100, async function(key,callback){
        // cache-miss data-retrieval from backing-store
            // do something using key
              // load data from a database or file
              // or just compute some stuff that takes time
        let result = myDataLoadAlgorithm(key);
     	callback(result);
},100000000 /* cache element lifetime milliseconds */);
```

then it uses this backing-store function whenever RAM can not hold some of cached content anymore (which picks a victim slot in the LRU to be refreshed of its value). In other words, this is what cache-miss algorithm runs after finding a victim slot to fill with new data.

Getting values is as easy as this: 

```JavaScript
cache.get(5, function(result){ console.log(result); });
cache.getMultiple(function(results){ console.log(results); }, 5, 6, 7, 8 ,9, 10);
```

here the result comes from backing-store the first time its called. Any other get call to same key results in RAM-backed data fetch which is much faster. The key can be an integer or a string. 

In both get and getMultiple methods, the inner-operations are handled asynchronously. This hides latencies of all cache-misses in-flight. Since the soft belly of caching algorithms are "cache miss" operations, this project aims to optimize that part while keeping the "cache hit" 
as scalable as possible by the (second-chance) CLOCK algorithm.
