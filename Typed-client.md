Typed clients are best way to create some sort of internal service based on external API calls. It is separate class, where you can add your own methods and still use API calls in them to make some more elaborate logic and mappings in stead of simple API endpoint calls.

# Configuration

`RestClient` expects to receive its configuration object (either directly on constructing or via dependency Injection).\
This should be created as simple POCO class, deriving from `RestServiceSettings` class in package. Your class can be empty, if you do not require any special headers or authentication to be set up.

```c#
public class ClientSettings : RestServiceSettings
{
}
```

When creating an object from this class to supply for your client class (see chapter below), the only property you should provide is service base address:

```C#
var apiClientSettings = new ClientSettings
{
    BaseAddress = "https://httpbin.org",
};
```

If you want to use `Microsoft.Extensions.Configuration` to read this object from configuration, add something like this to your appsettings.json:

```json
{
  "RestClient": {
    "BaseAddress": "https://httpbin.org"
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
public class TypedClient : AbstractRestClient, ITypedClient
{
    // Constructor expecting HttpClient instance. For settings use your settings class (described in chapter above).
    public TypedClient(HttpClient httpClient, ClientSettings settings, ILogger<TypedClient> logger) : base(httpClient, settings, logger)
    { }

    public async Task MyMethod()
    {
        // Any of your code, for example call to API
       await this.PostAsync("/api/audit", true);
    }
}

// Inheriting IRestClient will allow to access extension methods, which are implemented in AbstractRestClient
public interface ITypedClient : IRestClient
{
    Task MyMethod();
}
```

## Dependency injection setup

For `Microsoft.Extensions.DependencyInjection` this is how to get everything registered and wired up for use:

```C#
services.AddHttpClient<ITypedClient, TypedClient>();
services.AddSingleton(apiClientSettings); // get config object into container, so it is passed to TypedClient constructor.
```

## Usage

In any other class, where you need access to API, just inject `ITypedClient` interface in its constructor and use its own methods (added by you to `TypedClient`) or HttpClient extension methods for GET, POST etc. calls available through `IRestClient`

```C#
public class BusinessLogic
{
    // holder to typed client instance
    private readonly ITypedClient _client;

    // Constructor
    public BusinessLogic(ITypedClient client) => _client = client;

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
public class TypedClient : AbstractRestClient
{
    // Constructor expecting HttpClient instance. For settings use your settings class (described in chapter above).
    public TypedClient(HttpClient httpClient, ClientSettings settings, ILogger<TypedClient> logger) : base(httpClient, settings, logger)
    { }
}
```

## Dependency injection setup

For `Microsoft.Extensions.DependencyInjection` this is how to get everything registered and wired up for use:

```C#
services.AddHttpClient<TypedClient>();
services.AddSingleton(apiClientSettings); // get config object into container, so it is passed to TypedClient constructor.
```

## Usage

In any other class, where you need access to API, just inject `TypedClient` in its constructor and use its own methods (added by you to `TypedClient`) or HttpClient extesions methods for GET, POST etc. calls.

```C#
public class BusinessLogic
{
    // holder to typed client instance
    private readonly TypedClient _client;

    // Constructor
    public BusinessLogic(TypedClient client) => _client = client;

    // Your business logic method
    public async Task<double> GetPrice(int carId)
    {
        return await _client.GetAsync<double>("/api/cars/{id}/price", new PathParameters("id", carId));
    }
}
```