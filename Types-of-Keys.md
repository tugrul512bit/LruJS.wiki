Any type of key can be given. Underlying key-value storage is ```new Key()```. Cache-miss performance with Map is better than using plain object for mapping from keys to values. 

Benchmark for 1000000 keys (in milliseconds unit):

```JavaScript
"use strict";

let Lru = require("./lrucache.js").Lru;

let miss=0;
let hit_miss = 0;
let cache = new Lru(10000 /* enough to hold 100x100 pixels */, async function(key,callback){
	miss++;
    	callback(key);
},100000000 /* cache element lifetime milliseconds */);

let rep = 0;
function test()
{
	miss=0;
	let ctr=0;
	let t = Date.now();
	for(let i=0;i<1000000;i++)
		cache.get(Math.floor(Math.random()*1000000).toString(),function(result){ 
			ctr++; 
			if(ctr==1000000){ 
				console.log((Date.now()-t)+"ms      cache hit="+(100*(1000000-miss)/1000000)+"%"); 
				if(rep<10) { rep++; test(); }
			} 
		});
}

test();
```

Integer keys, all cache-hits:

```
704ms      cache hit=99.9%
1280ms      cache hit=100%
1259ms      cache hit=100%
647ms      cache hit=100%
641ms      cache hit=100%
642ms      cache hit=100%
638ms      cache hit=100%
656ms      cache hit=100%
646ms      cache hit=100%
648ms      cache hit=100%
643ms      cache hit=100%
```

String keys, all cache-hits:

```
769ms      cache hit=99.9%
1430ms      cache hit=100%
1383ms      cache hit=100%
707ms      cache hit=100%
722ms      cache hit=100%
707ms      cache hit=100%
723ms      cache hit=100%
731ms      cache hit=100%
729ms      cache hit=100%
718ms      cache hit=100%
716ms      cache hit=100%

```

Object keys, all cache-hits:

```
636ms      cache hit=99.9%
981ms      cache hit=100%
975ms      cache hit=100%
561ms      cache hit=100%
568ms      cache hit=100%
573ms      cache hit=100%
564ms      cache hit=100%
556ms      cache hit=100%
566ms      cache hit=100%
560ms      cache hit=100%
566ms      cache hit=100%

```

Seems like object keys are fastest but I had to add an array to hold their references so that they are not anonymous/temporary for the cache (which makes them unique for each even if they are same stringify result).