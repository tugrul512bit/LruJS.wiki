When constructor parameter ```elementLifeTimeMs``` is set to ```0```, it causes cache items to have infinite life-time (outdated only when eviction is needed) and 5x faster lookup in cache-hit (but not much for cache-miss as its generally much slower like reading a file or downloading content taking microseconds/milliseconds).

Integer keys are generally ea