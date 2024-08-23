## Configuring your Godot project

### Draw a reference to the library

Add a reference to GoDough
```xml
<Project Sdk="Godot.NET.Sdk/4.0.2">
  <!-- ... -->
  <ItemGroup>
    <PackageReference Include="Hobart2967.GoDough" Version="1.0.0" />

    <PackageReference Include="Microsoft.Extensions.Hosting" Version="6.0.0" />
    <!-- ... -->
```

### Create AppHost Base class

As a central entry point, GoDough needs an AppHost, tailored right to your needs.
This is also considered as the AppHost that you may know from .NET Core Rest services:

```cs
    using Godot;
    using GoDough.Composition.Extensions;
    using GoDough.Runtime;
    using GoDough.Runtime.LivecycleHooks;
    using Microsoft.Extensions.DependencyInjection;

    public class GwenAppHost : AppHost {
      #region Ctor
      public GwenAppHost(Node autoLoadNode)
        : base(autoLoadNode) { }
      #endregion
    }
    ```

During your implementations, this class is enriched with basic bootup information, like services in your dependency container and many more.

### Create an Autoload Script for initializing the GoDough AppHost

1. Visit `Project`  Menu
2. Then go for `Project Settings..`
3. Select `Autoload Tab`
4. Add a new C# Script here. Call it whatever you like, e.g. "AppHostLoader"

This script is loaded upon start of your game project. Modify the script so that it actually refers to the AppHost, calling it right after booting your game app:

```cs
using Godot;

      public partial class AppHostLoader : Node {
        #region Properties
        public GwenAppHost AppHost { get; private set; }
        #endregion

        #region Ctor
        public AppHostLoader() {
          this.AppHost = new GwenAppHost(this);
        }
        #endregion

        #region Public Methods
        public override void _Ready() {
          this.AppHost.Start();
        }

        public override void _Process(double delta) {
          this.AppHost.Process(delta);
        }

        public override void _PhysicsProcess(double delta) {
          this.AppHost.PhysicsProcess(delta);
        }

        public override void _Input(InputEvent ev) {
          this.AppHost.PhysicsProcess(delta);
        }
        #endregion
      }
      ```
