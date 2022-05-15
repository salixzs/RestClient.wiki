There are three ways on how to add request headers to calls:
1. From RestClient configuration (static-ly added to all requests)
2. Overriding `GetCommonHeaders()` method.
3. Passing in request itself.

Headers with the same key are getting overridden in the same order:
1. Configuration header is overridden by ones specified in `GetCommonHeaders()` method
2. Request headers (parameter) is overriding [same] headers set globally.

# Static headers from settings

Setting headers globally to all requests is done via RestClient settings.

```C#
new RestServiceSettings
{
    BaseAddress = "http://mypc/webapi",
    RequestHeaders = new Dictionary<string, string>
    {
        { "Accept", "string/xml" },
        { "ClientId", "ABC123" }
    }
}
```

As these settings can be loaded from configuration file, they can be added there to read them together with other settings:

```json
{
  "RestClient": {
    "BaseAddress": "https://httpbin.org",
    "RequestHeaders": {
        "Accept": "string/xml",
        "ClientId": "ABC123"
    }
  }
}
```


# Calculated common headers

In case when you want a globally added header, but still want it to change, based on some state changes in code (e.g. passing Locale in all requests, based on current user), you should override method `GetCommonHeaders()` in your client definitions.

```C#
public class HeaderClient : AbstractRestClient, IHeaderClient
{
    private readonly IUserDataService _userData;

    public HeaderClient(HttpClient httpClient, ClientSettings settings, ILogger<TypedClient> logger, IUserDataService userData)
        : base(httpClient, settings, logger)
    {
        _userData = userData;
    }

    // THIS IS THE METHOD OVERRIDE YOU NEED!
    protected override Dictionary<string, string> GetCommonHeaders()
    {
        string locale = _userData.GetLocale();
        return new Dictionary<string, string> { { "Locale", locale } };
    }
}
```



# Per-Request headers

If you want to add (or override global) headers to one particular request, complete client methods have a parameter to add it.

```C#
// ... somewhere in your business logic classes....
await myClient.GetAsync("endpoint-address", null, null, null, new Dictionary<string, string> { { "MyHeader", "HeaderValue" } });
```