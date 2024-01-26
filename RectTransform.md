On this page you can familiarize yourself with the extension methods of the `RectTransform` class.

## `SetSizeDelta`

Sets the size of the element.

```csharp
rectTransform.SetSizeDeltaY(100f);
```

## `SetAnchorMin`

Sets the position of the minimum anchor.

```csharp
rectTransform.SetAnchorMinX(1f);
```

## `SetAnchorMax`

Sets the maximum anchor position.

```csharp
rectTransform.SetAnchorMaxY(1f);
```

## `SetOffsetMin`

Sets the offset from the bottom left edge.

```csharp
// Offset from the bottom of the anchors by 100 units.
rectTransform.SetOffsetMinY(100f);
```

## `SetOffsetMax`

Sets the offset from the top right edge.

```csharp
// Offset from the top of the anchors by 100 units.
rectTransform.SetOffsetMaxY(100f);
```

## `SetLeft`, `SetTop`, `SetRight` and `SetBootom`

Sets the offset from any side. These methods do the same thing as `SetOffsetMin` or `SetOffsetMax`, just the names are clearer.

```csharp
// Offset from the top of the anchors by 100 units.
rectTransform.SetTop(100f);
```

## `SetAnchoredPosition`

Sets the position relative to the anchors.

```csharp
rectTransform.SetAnchoredPositionX(0f);
```

## `SetAnchoredPosition3D`

Sets the position relative to the anchors, taking into account the `z` axis.

```csharp
rectTransform.SetAnchoredPosition3DXZ(1f, 2f);
```

## `SetPivot`

Sets the support points (also known as pivot points) of the element. Changing the fulcrum will change the element's position relative to its parent.

```csharp
rectTransform.SetPivotX(0.5f);
```

## `SetPivotOnly`

Sets the pivot point of an element without changing the position of the element relative to its parent.

```csharp
rectTransform.SetPivotOnlyY(1f);
```