## Introduction
Using GoDough, you can bind child nodes in an easy way, instead of always have to request them via "GetNode".

## Using property name as node name.

1. Declare a node as "Unique Node" inside the scene.
2. Attach script to scene
3. Inside the script, create a property with the exact same name as the unique node.
4. Add `[UniqueNode]` attribute to that property
5. Inside the `_Ready` callback method, add a call to `this.BindToViewModel()`.

    ```cs
    using Godot;
    using GoDough.Visuals;
    using GoDough.Visuals.Attributes;

    public partial class MyPopup : Panel
    {
      [UniqueNode]
      public LineEdit MyTextField { get; set; }

      public override void _Ready() {
        this.BindToViewModel();
      }
    }
    ```

## Using a different property name than the node's name.
1. Declare a node as "Unique Node" inside the scene.
2. Attach script to scene
3. Inside the script, create a property that should hold the desired node.
4. Add `[UniqueNode("MyUniqueNodeName")]` attribute to that property. The string should contain the name that you gave it in Godot editor.
5. Inside the `_Ready` callback method, add a call to `this.BindToViewModel()`.

    ```cs
    using Godot;
    using GoDough.Visuals;
    using GoDough.Visuals.Attributes;

    public partial class MyPopup : Panel
    {
      [UniqueNode("MyUniqueNodeName")]
      public LineEdit MyTextField { get; set; }

      public override void _Ready() {
        this.BindToViewModel();
      }
    }
    ```
