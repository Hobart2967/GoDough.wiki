- [What are components?](#what-are-components)
- [Registering the global component factory](#registering-the-global-component-factory)
  - [Create a component definition](#create-a-component-definition)
  - [Registering the component](#registering-the-component)
  - [Creating an instance of the component](#creating-an-instance-of-the-component)

## What are components?

GoDough supports you when you would like to follow a component based architecture. It actually provides shortcuts to create components of your view control compositions and instantiate them as you need then.

## Registering the global component factory

Inside your `IServiceCollection` configuration, add:

```cs
  using GoDough.Visuals.Components;

    // ...
    public override void ConfigureServices(IServiceCollection services) {
      //...
      services
        .AddComponentFactory();
    }
```

### Create a component definition

Assuming we want to have a component with just a button (e.g. a modal), you can design your view within a `*.tscn` file. This can then be linked to your component via a `[SceneBinding]` attribute.
When you then also define the `[UniqueNode]` Attributes for all view controls you need in Code, You will have a complete view connection class with properties holding a reference to your view controls.

```cs
using Godot;
using GoDough.Visuals.Attributes;
using GoDough.Visuals.Components;

namespace Game.Client.Scenes.CharacterList {
  [SceneBinding("res://prefabs/my-component.tscn")]
  public class MyComponent : Component<Camera3D> { // Make sure to set the correct root type as generic, otherwise set "Node".
    [UniqueNode]
    public Button MyButton { get; set; }
  }
}
```

### Registering the component

Inside your `IServiceCollection` configuration, add:

```cs
public override void ConfigureServices(IServiceCollection services) {
  services.AddTransient<MyComponent>();
}
```

### Creating an instance of the component

Inject `ComponentFactory` into your class, then run:

```csharp
var myComponent = this.ComponentFactory.Create<CharacterComponent>();

var rootNode = characterComponent.SceneRoot; // Access Node
```

Now you can use `rootNode` to add your component to another view UI tree.