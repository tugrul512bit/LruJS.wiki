Setting multiple values with local synchronization:

```JavaScript
    let pairs = [];
    for(let j=0;j<N_concurrency;j++)
    {
        pairs.push({key:5, value:100});
    }

    let bench_time = Date.now();

    for(let i=0;i<N_access;i+=N_concurrency)
    {
        /* constant key = only 1 database-read should happen */
        let values = await cache.setMultipleAwaitable(... pairs);    
    }
```

All key-value pairs (``` {key:foo, value:bar} ```) in the pairs array are processed asynchronously and they all join in a Promise that is awaitable.