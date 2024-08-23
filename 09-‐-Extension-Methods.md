- [Aabb](#aabb)
  - [ConvertToMesh](#converttomesh)
- [Color](#color)
  - [WithAlpha](#withalpha)
- [Resource](#resource)
  - [DuplicateWith](#duplicatewith)
- [Node](#node)
  - [GetContentsBoundingBox](#getcontentsboundingbox)
  - [ClearAllChildren](#clearallchildren)
  - [FindAllChildren](#findallchildren)
- [MeshInstance3D](#meshinstance3d)
  - [GetGlobalAabb](#getglobalaabb)
  - [GetRotatedAndTransformedAabb](#getrotatedandtransformedaabb)
- [Vector3](#vector3)
  - [Copy](#copy)
  - [CopyWith](#copywith)

## Aabb

### ConvertToMesh

Converts an Aabb information to a mesh, e.g. for debugging purposes. For example, if you want to see the exact maximum measures of a 3D Object.

```cs
var mesh = aabb.ConvertToMesh(Colors.Lime);
```

## Color

### WithAlpha

```cs
var colorWithAlpha = color.WithAlpha(.1f);
```

Copies the original R, G, B information of the color and adds an alpha channel. Returns a new instance of Color.

## Resource

### DuplicateWith

Creates a copy of the given resource and applies the specified modifications. Useful for e.g. copying style objects and modifying just colors:

```cs
style.DuplicateWith<StyleBoxFlat>(style => {
  style.BgColor = Color.FromHtml("5c5c5c");
});
```

## Node

### GetContentsBoundingBox

Aggregates the rotated and transformed (see MeshInstance3D) `Aabb`s by merging them, then returns the absolute variant of the aggregation. The result is the nodes group bounding box.

```cs
var boundingBox = nodes.GetContentsBoundingBox();

// X, Y, Z dimensions.
Vector3 size = boundingBox.Value.Size;
```

### ClearAllChildren

Clears all children of the current node.

### FindAllChildren

Recursively finds all nodes matching the given condition.

```cs
var visualInstances = sceneRoot
  .FindAllChildren(x => x is VisualInstance3D)
  .OfType<VisualInstance3D>();
```

## MeshInstance3D

### GetGlobalAabb

Re-Implementation of https://github.com/godotengine/godot/pull/66940

### GetRotatedAndTransformedAabb

Gets the Aabb with respect to `GlobalRotation` and `GlobalTransform.Basis.Scale`.

## Vector3

### Copy

Simply copies the vector.

### CopyWith

Copies the vector with overriding the specified XYZ-segments of it. Passing `null` as value will cause the copy operation to use the source value.

```cs

Vector3 vector = new Vector3(1, 2, 3);
Vector3 secondVector = vector.CopyWith(null, 5, null);
// Result: 1, 5, 3
