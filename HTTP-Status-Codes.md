# Configuration of cacheable status codes

The `HttpCachingHandler` in Cashew has support for configurating which HTTP status codes should be cached. The ones that are cacheable by default are the following:

```csharp
public HttpStatusCode[] CacheableStatusCodes { get; set; } = {
            HttpStatusCode.OK, HttpStatusCode.NonAuthoritativeInformation, HttpStatusCode.NoContent,
            HttpStatusCode.PartialContent, HttpStatusCode.MultipleChoices, HttpStatusCode.MovedPermanently,
            HttpStatusCode.NotFound, HttpStatusCode.MethodNotAllowed, HttpStatusCode.Gone,
            HttpStatusCode.RequestUriTooLong, HttpStatusCode.NotImplemented,
};
```

If you want to change which status codes are cacheable, you can do it by as shown be below:

```csharp
//We only want to cache responses with status 200
httpCachingHandler.CacheableStatusCodes = new[] { HttpStatusCode.OK };
```