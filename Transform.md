On this page you can familiarize yourself with the extension methods of the `Transform` class.

## `SetPosition`

Setting a new global position along the desired axis.

```csharp
transform.SetPositionX(1f);
```

## `SetLocalPosition`

Setting a new local position along the desired axis.

```csharp
transform.SetLocalPositionXZ(1f, 2f);
```

## `SetEulerAngles`

Setting global rotation through Euler angles along the desired axis.

```csharp
transform.SetEulerAnglesX(45f);
```

## `SetLocalEulerAngles`

Setting local rotation through Euler angles along the desired axis.

```csharp
transform.SetLocalEulerAnglesX(45f, 90f);
```

## `SetLocalScale`

  Setting the local scale along the desired axis.

```csharp
transform.SetLocalScale(2f); // Uniform scale.
transform.SetLocalScaleYZ(1f, 2f);
```

## `Reset`

  Reset the transformation state to default values (position and rotation to zero, scale to one).

```csharp
transform.Reset();
```

## `SetToPreviousSibling`

Moves one position up in the hierarchy.

```csharp
transform.SetToPreviousSibling();
```

## `SetToNextSibling`

Moves one position down in the hierarchy.

```csharp
transform.SetToNextSibling();
```

## `GetPreviousSiblingTransform`

Returns the `Transform` component of the previous game object in the hierarchy.

```csharp
transform.GetPreviousSiblingTransform();
```

## `GetNextSiblingTransform`

Returns the `Transform` component of the next game object in the hierarchy.

```csharp
transform.GetNextSiblingTransform();
```

## `GetAllSiblingObjects`

Returns all objects (their `Transform` components) located at the same level as the current one.

```csharp
var siblings = transform.GetAllSiblingObjects();
```

## `GetChilds`

Returns all child objects.

```csharp
var childs = transform.GetChilds();
```

## `GetRandomChild`

Returns an arbitrary child object.

```csharp
var child = transform.GetRandomChild();
```

## `AddChilds`

Will add child objects.

```csharp
var childs = new List<Transform>() { child1, child2 };
transform.AddChilds(childs); // also supports params arrays.
```

## `DestroyChilds`

Will delete all child objects.

```csharp
transform.DestroyChilds();
```

## `DestroyChildsWhere`

Will delete all child objects based on condition.

```csharp
transform.DestroyChildsWhere(c => c.name == "Enemy");
```

## `DestroyChild`

Will delete a child object by index.

```csharp
transform.DestroyChild(1);
```

## `DestroyFirstChild`

  Will delete the first child object.

```csharp
transform.DestroyFirstChild();
```

## `DestroyLastChild`

Will delete the first or last child object.

```csharp
transform.DestroyLastChild();
```

## `AsRect`

Will cast `Transform` to type `RectTransform`. If casting is not possible, it will return `null`.

```csharp
var rectTransform = transform.AsRect();
```