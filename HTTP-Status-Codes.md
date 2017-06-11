# Configuration of cacheable status codes

The `HttpCachingHandler` in Cashew has support for configurating which HTTP status codes should be cached. This can be done in the following way:

```csharp
//We only want to cache responses with status 200
httpCachingHandler.CacheableStatusCodes = new[] { HttpStatusCode.OK };
```