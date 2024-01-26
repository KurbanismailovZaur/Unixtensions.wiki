On this page you can familiarize yourself with extension methods for the `Scene` type.

## `FindObjectOfType`

  Searches for an object with the specified component in the scene.

```csharp
var renderer = go.scene.FindObjectOfType<SkinnedMeshRenderer>();
```

## `FindObjectsOfType`

  Searches for all objects with the specified component in the scene.

```csharp
var renderer = go.scene.FindObjectOfType<SkinnedMeshRenderer>();
```

## `ObjectsCount`

  Returns the total number of objects in the scene.

```csharp
print(gameObject.scene.ObjectsCount());
```

## `SceneReference`

You can reference a scene directly from any script field. To do this, declare a field of type `SceneReference`. In your code, use the `Path` member to get the scene path, or simply specify a scene object to use an implicit cast from `SceneReference` to `string`.

```csharp
//Declare a field in any script.
public SceneReference_scene;
```

![198889672-f7d76d01-96c2-43de-bde2-c010b07d6170](https://github.com/KurbanismailovZaur/Extensions/assets/5365111/10f6c9f1-0781-4e0e-a00d-cb44e416ce40)

To load a scene, make sure it is added to `Build Scenes`, and then use this code:

```csharp
// Load the scene.
SceneManager.LoadScene(_scene);
```
