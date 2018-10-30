## Definition
When using the [[Cache Interceptor]] you might want clear the cache, this is when the Cache Clear Interceptor is useful. Informing the cache name created with the [[Cache Interceptor]] this will delete any cache associated with it.

## Details
![Cache Clear](https://github.com/marceloaguiarr/heimdallwiki/blob/master/assets/img/interceptors/cache_clear.png)

**Name**: Simple name for your interceptor

**Description**: A simple description for your interceptor

**Life Cycle**: The appropriate life cycle for the interceptor

* Life cycles allowed:
  * Api
  * Plan
  * Resource
  * Operation

## Content: Configuration of the interceptor
**JSON example**:
```json
{
  "cache": "cache-name"
}
```

**cache**: name of the cache you want to be cleared