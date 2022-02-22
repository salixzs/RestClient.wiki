Named clients similar to factory clients, but they use named pool of HttpClient instances issued by named IHttpClientFactory. This approach may separate several API clients from one-another, if you have more than one. The same can do also typed clients, which to me is better option to pursue.

# Configuration

`RestClient` expects to receive its configuration object (either directly on constructing or via dependency Injection).\
This should be created as simple POCO class, deriving from `RestServiceSettings` class in package. Your class can be empty, if you do not require any special headers or authentication to be set up.

```c#
public class ClientSettings : RestServiceSettings
{
}
```

When creating an object from this class to supply for your client class (see chapter below), you should provide two properties for it:

```C#
var apiClientSettings = new ClientSettings
{
    BaseAddress = "https://httpbin.org",
    FactoryName = "httpBin"
};
```

If you want to use `Microsoft.Extensions.Configuration` to read this object from configuration, add something like this to your appsettings.json:

```json
{
  "RestClient": {
    "BaseAddress": "https://httpbin.org",
    "FactoryName": "httpBin"
  }
}
```
and then bind/get it into your class object:
```C#
var apiClientSettings = configuration.GetSection("RestClient").Get<ClientSettings>;
```

# Class with interface

This would allow you to replace your API client with mocks in unit tests.

```c#
public class NamedClient : AbstractRestClient, INamedClient
{
    // Constructor expecting HttpClientFactory instance. For settings use your settings class (described in chapter above).
    public NamedClient(IHttpClientFactory httpClientFactory, ClientSettings settings, ILogger<NamedClient> logger) : base(httpClientFactory, settings, logger)
    { }

    public async Task MyMethod()
    {
        // Any of your code, for example call to API
       await this.PostAsync("/api/audit", true);
    }
}

// Inheriting IRestClient will allow to access extension methods, which are implemented in AbstractRestClient
public interface INamedClient : IRestClient
{
    Task MyMethod();
}
```

## Dependency injection setup

For `Microsoft.Extensions.DependencyInjection` this is how to get everything registered and wired up for use:

```C#
services.AddHttpClient(apiClientSettings.FactoryName);
services.AddTransient<INamedClient, NamedClient>();
services.AddSingleton(apiClientSettings); // get config object into container, so it is passed to NamedClient constructor.
```

## Usage

In any other class, where you need access to API, just inject `INamedClient` interface in its constructor and use its own methods (added by you to `NamedClient`) or HttpClient extension methods for GET, POST etc. calls available through `IRestClient`

```C#
public class BusinessLogic
{
    // holder to typed client instance
    private readonly INamedClient _client;

    // Constructor
    public BusinessLogic(INamedClient client) => _client = client;

    // Your business logic method
    public async Task<double> GetPrice(int carId)
    {
        await _client.MyMethod();
        return await _client.GetAsync<double>("/api/cars/{id}/price", new PathParameters("id", carId));
    }
}
```

# Simple class (no interface)

If you are not into abstracting it for unit-testing you can create client class without interface and wire it up for use as concreate class.

```c#
public class NamedClient : AbstractRestClient
{
    // Constructor expecting HttpClientFactory instance. For settings use your settings class (described in chapter above).
    public NamedClient(IHttpClientFactory httpClientfactory, ClientSettings settings, ILogger<NamedClient> logger) : base(httpClientFactory, settings, logger)
    { }
}
```

## Dependency injection setup

For `Microsoft.Extensions.DependencyInjection` this is how to get everything registered and wired up for use:

```C#
services.AddHttpClient(apiClientSettings.FactoryName);
services.AddTransient<NamedClient>();
services.AddSingleton(apiClientSettings); // get config object into container, so it is passed to NamedClient constructor.
```

## Usage

In any other class, where you need access to API, just inject `NamedClient` in its constructor and use its own methods (added by you to `NamedClient`) or HttpClient extesions methods for GET, POST etc. calls.

```C#
public class BusinessLogic
{
    // holder to typed client instance
    private readonly NamedClient _client;

    // Constructor
    public BusinessLogic(NamedClient client) => _client = client;

    // Your business logic method
    public async Task<double> GetPrice(int carId)
    {
        return await _client.GetAsync<double>("/api/cars/{id}/price", new PathParameters("id", carId));
    }
}
```