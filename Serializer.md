Package by default uses Json.Net serializer internally without any need of setting it up.

In case you want to swap it to `System.Text.Json` serializer (also included in package) or wire up your own, you just have to use extended constructor for your rest client.

# System.Text.Json

It is included in package and you just have to register it with dependency injection:

```C#
services.AddScoped<IObjectSerializer, SystemTextJsonObjectSerializer>();
```
and then use extended constructor on your rest client class:

```C#
ublic class TypedClient : AbstractRestClient
{
    public TypedClient(
            HttpClient httpClient, 
            ClientSettings settings,
            ILogger<TypedClient> logger,
            IObjectSerializer serializer)
        : base(httpClient, settings, logger, serializer)
    { }
}
```

That's it. Now it uses `System.Text.Json` for serialization needs.

# Using own serializer

For that you have to create class and implement `IObjectSerializer` interface, which has only two methods - serialize and deserialize.\
After that its the same as with System.Text.Json above, just register it and add to rest client constructor.

```C#
services.AddScoped<IObjectSerializer, MyCoolSerializer>();
```
