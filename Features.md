**Flush:** writes all edited cache slots to backing-store and sets them as out-of-date. This should not be used asynchronously with gets and sets.

**Set:** Asynchronously writes a value to cache and cache decides where to keep the data (RAM or backing-store).

**Get:** Asynchronously reads a value from cache. If value is not in cache, reads it from backing-store and starts caching asynchronously.

**Set Multiple:** Sets multiple values to multiple keys asynchronously to each other.

**Get Multiple:** Gets multiple values from multiple keys asynchronously to each other.

All get and set methods return the values they were given (or found) from callbacks to the caller.