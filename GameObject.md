On this page you can familiarize yourself with the extension methods of the `GameObject` class.

## `GetOrAddComponent`

Gets an already existing component on the game object, or if there is none, creates and gets it:

```csharp
var collider = gameObject.GetOrAddComponent<BoxCollider>();
```

## `TryGetComponentInChildren`

  Finds the component on child objects (including the current one).

```csharp
var rend = go.TryGetComponentInChildren<Renderer>(out Renderer renderer);
```

## `TryGetComponentInParent`

  Finds the component on parent objects (including the current one).

```csharp
var rend = go.TryGetComponentInParent<Renderer>(out Renderer renderer);
```

## `IsInLayerMask`

Checks whether the game object is in the specified layer mask.

```csharp
var mask = LayerMask.GetMask("Default", "Enemies", "Bonuses")
var result = gameObject.IsInLayerMask(mask);
```

## `IsInLayers`

Checks whether the game object is in one of the specified layers.

```csharp
var result = gameObject.IsInLayers("Default", "Enemies", "Bonuses");
```

## `SetLayerRecursive`

Recursively sets layers to the entire hierarchy of the specified game object.

```csharp
var result = gameObject.SetLayerRecursive("Enemies");
```

<aside>
💡 You can also specify its number instead of the layer name.

</aside>