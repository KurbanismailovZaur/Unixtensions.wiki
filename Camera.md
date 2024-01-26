On this page you can familiarize yourself with the extension methods of the `Camera` class.

## `SetBackgroundColor`

Changes the background color.

```csharp
Camera.main.SetBackgroundColorRB(1f, 1f);
```

## `SetLensShift`

Changes the lens offset.

```csharp
Camera.main.SetLensShiftX(1f);
```

## `SetPixel`

Change any property of the camera pixel coordinates on the screen using the following methods: `SetPixelRectCenter`, `SetPixelRectPosition`, `SetPixelRectHeight`, `SetPixelRectWidth`, `SetPixelRectMax`, `SetPixelRectMin`, `SetPixelRectSize`, `SetPixelRectX`, ` SetPixelRectY`, ` SetPixelRectXMax`, `SetPixelRectYMax`, `SetPixelRectXMin`, `SetPixelRectYMin`.

```csharp
Camera.main.SetPixelRectXMin(125f);
```

## `SetRect`

Change any property of normalized camera coordinates on the screen using the following methods: `SetRectCenter`, `SetRectPosition`, `SetRectHeight`, `SetRectWidth`, `SetRectMax`, `SetRectMin`, `SetRectSize`, `SetRectX`, `SetRectY`, ` SetRectXMax`, `SetRectYMax`, `SetRectXMin`, `SetRectYMin`.

```csharp
Camera.main.SetRectMax(new Vector2(1f, 1f));
```

## `SetSensorSize`

Sets the camera sensor size.

```csharp
Camera.main.SetSensorSizeX(25f);
```

## `SetTransparencySortAxis`

Sets the sorting axis for transparent objects.

```csharp
Camera.main.SetTransparencySortAxisX(1f);
```

## `WorldToScreenPoint`

  Converts global coordinates to screen coordinates taking into account the `CanvasScaler` component.

```
var position = GetSomePosition();
var scaler = GetComponentInParent<CanvasScaler>();
var point = Camera.main.WorldToScreenPoint(position, scaler);
```

<aside>
💡 The regular `Camera.main.WorldToScreenPoint` method, which does not accept a `scaler`, does not take into account the scale factor, and therefore the value it returns will be offset from the expected position on the canvas.

</aside>