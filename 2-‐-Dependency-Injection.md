## Enabling AppHost Configure Service override

To add services to the dependency container, add a `ConfiugureServices` method to your AppHost class:

```cs
public class GwenAppHost : AppHost {
  // ...

  public override void ConfigureServices(IServiceCollection services)
  {
    // Call base.ConfigureServices to not loose any basic functionality
    base.ConfigureServices(services);

    // Add MyService to the dependency container.
    services
      .AddSingleton<MyService>();
  }

  // ...

}
```

