- [Adding Logger to Nodes](#adding-logger-to-nodes)
- [Configuring Log Level](#configuring-log-level)

## Adding Logger to Nodes

You can use the logging capabilities from `Microsoft.Extensions.Logging` inside your Godot Node Scripts. To do so, inject a `ILogger<T>` interface into your node. Then you can create logging as you would like to!

```cs
using Microsoft.Extensions.Logging;
using GoDough.Composition.Attributes;
using GoDough.Composition.Extensions;

public partial class MyNode : Node {
  // Add [Inject] property to any injected service
  [Inject]
  public ILogger<MyNode> Logger { get; set; }

  public override void _Ready() {
    this.WireNode();

    // Log something
    this.Logger.LogDebug("Node is ready.");
  }
}
```

This will result in:

```
[07.05.2023 18:14:34] [Debug] [MyNode] Node is ready.
```

## Configuring Log Level

By default, the application sets `LogLevel.Trace` for apps that are running with `Godot.OS.IsDebugBuild() == true`.
For Non-Debug Builds, it will run with the .NET Core Defaults.
