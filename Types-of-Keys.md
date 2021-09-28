Any type of key can be given. Underlying key-value storage is ```new Key()```. Cache-miss performance with Map is better than using plain object. 

Benchmark for 1000000 string keys (in milliseconds unit):



Output:

```
805
1385
1462
765
762
776
760
756
757
762
768
```


Benchmark for 1000000 integer keys (in milliseconds unit):



Output:

```
775
1309
1303
732
734
732
715
730
732
733
722

```

It runs at nearly same speed for integers and strings (of several characters)

Object keys (milliseconds per 1000000 get requests):

```
1791
2299
2416
1430
1472
1403
1390
1434
1474
1344
1353

```

Object keys have half performance compared to strings and integers. 

Test system: FX8150 at 2.1GHz, 1 channel DDR3 1600MHz RAM (4GB), Ubuntu 18.04 LTS, NodeJs 14.12

**Old version:**

Cache was tested for integer keys and string keys. Both work ok but integer keys tend to perform a bit better than string keys as the underlying data-structure that stores keys becomes an array or a map. On the other hand, any object as key should be ok as long as it is stringified on user and parsed on cache.

```JavaScript
"use strict";

let Lru = require("./lrucache.js").Lru;

let cache = new Lru(10000 /* enough to hold 100x100 pixels */, async function(key,callback){
    	callback(JSON.parse(key).data + 1);
},100000000 /* cache element lifetime milliseconds */);

cache.get(JSON.stringify({data:3}),function(result){ console.log(result); });
```

--------------

String key benchmark:

```JavaScript
"use strict";

let Lru = require("./lrucache.js").Lru;


let cache = new Lru(10000 /* enough to hold 100x100 pixels */, async function(key,callback){
    	callback(key);
},100000000 /* cache element lifetime milliseconds */);

let rep = 0;
function test()
{
	let ctr=0;
	let t = Date.now();
	for(let i=0;i<1000000;i++)
		cache.get(Math.floor(Math.random()*5000).toString(),function(result){ 
			ctr++; 
			if(ctr==1000000){ 
				console.log(Date.now()-t); 
				if(rep<10) { rep++; test(); }
			} 
		});
}

test();
```

output(milliseconds):
```
905
1546
1523
887
880
880
894
894
879
925
907

```

-------------

Integer key benchmark:

```JavaScript
"use strict";

let Lru = require("./lrucache.js").Lru;


let cache = new Lru(10000 /* enough to hold 100x100 pixels */, async function(key,callback){
    	callback(key);
},100000000 /* cache element lifetime milliseconds */);

let rep = 0;
function test()
{
	let ctr=0;
	let t = Date.now();
	for(let i=0;i<1000000;i++)
		cache.get(Math.floor(Math.random()*5000),function(result){ 
			ctr++; 
			if(ctr==1000000){ 
				console.log(Date.now()-t); 
				if(rep<10) { rep++; test(); }
			} 
		});
}

test();
```

output (milliseconds):

```
815
1329
1360
785
791
847
801
788
785
801
818

```