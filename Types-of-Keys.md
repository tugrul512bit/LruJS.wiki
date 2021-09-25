Cache was tested for integer keys and string keys. Both work ok but integer keys tend to perform a bit better than string keys as the underlying data-structure that stores keys becomes an array or a map. On the other hand, any object as key should be ok as long as it is stringified on user and parsed on cache.

```JavaScript
"use strict";

let Lru = require("./lrucache.js").Lru;

let cache = new Lru(10000 /* enough to hold 100x100 pixels */, async function(key,callback){
    	callback(JSON.parse(key).data + 1);
},100000000 /* cache element lifetime milliseconds */);

cache.get(JSON.stringify({data:3}),function(result){ console.log(result); });
```