- [Waiting for a frame to be rendered](#waiting-for-a-frame-to-be-rendered)
- [IGodotApi](#igodotapi)
  - [LoadScene](#loadscene)
  - [LoadSceneAsync](#loadsceneasync)
  - [LoadShader](#loadshader)
  - [LoadShaderAsync](#loadshaderasync)
  - [\[Coming soon\] LoadResource](#coming-soon-loadresource)
  - [\[Coming soon\] LoadResourceAsync](#coming-soon-loadresourceasync)

## Waiting for a frame to be rendered

Sometimes, it is useful to wait for the next frame to have certain calculations done before continuing. This is where `WaitForNextFrame` comes in handy:

```cs
using GoDough.Runtime.Extensions;

using Godot;
using GoDough.Visuals;
using GoDough.Visuals.Attributes;

public partial class MyPopup : Panel
{
  public override void _Ready() {
    var task = this.NotifyAfterFrame();
  }

  public async void NotifyAfterFrame() {
    await this.WaitForNextFrame();

    // Do something after rendering next frame.
  }
}
```

## IGodotApi

The IGodotApi Object is provides useful abstractions for communicating with the API delivered by Godot.

### LoadScene

```cs
PackedScene LoadScene(string fileName);
```

Loads a Scene from a `*.tscn` file synchronously and returns it as `PackedScene`. This method also caches the request to load the resource, meaning that it will only be loaded once from disk. All upcoming requests after the first one will make the method return the very first one and its result (When resolved).

### LoadSceneAsync

```cs
TaskWithProgress<PackedScene> LoadSceneAsync(string fileName);
```

Same as `LoadScene`, but doing it asynchronously, while reporting back the current progress using a `TaskWithProgress` object. This can be useful to show, e.g. loading bars with progress information.

### LoadShader

```cs
Shader LoadShader(string fileName);
```

Loads a Shader from a `*.gdshader` file synchronously and returns it as `Shader`. This method also caches the request to load the resource, meaning that it will only be loaded once from disk. All upcoming requests after the first one will make the method return the very first one and its result (When resolved).

### LoadShaderAsync

```cs
TaskWithProgress<Shader> LoadShaderAsync(string fileName);
```

Same as `LoadShader`, but doing it asynchronously, while reporting back the current progress using a `TaskWithProgress` object. This can be useful to show, e.g. loading bars with progress information

### [Coming soon] LoadResource

Loads a Resource from a `*.tscn` file synchronously.

### [Coming soon] LoadResourceAsync

Same as `LoadResource`, but doing it asynchronously, while reporting back the current progress using a `TaskWithProgress` object. This can be useful to show, e.g. loading bars with progress information