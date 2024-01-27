On this page you can familiarize yourself with methods for extending the `Vector2`, `Vector2Int`, `Vector3`, `Vector3Int` and `Vector4` structures.

## `With`

  Replaces a vector component:

```csharp
// Assign a position with a zeroed value along the Y axis.
transform.position = otherTransform.position.WithY(0f);
```

## `Get`

Extracts a vector from any other vector:

```csharp
var vector = GetSomeVector();

// Create and return a new vector from components [z, x, y]
transform.position = vector.GetZXY();
```

## `Insert`

Inserts a component into a vector (except `Vector3Int` and `Vector4`):

```csharp
var vector2 = GetSomeVector2();

// Inserts the value 1f along the Y axis. From [x, y] You get [x, 1f, y].
transform.position = vector2.InsertY(1f);
```

## `MaxComponent`

  Returns the maximum component of a vector:

```csharp
var max = transform.position.MaxComponent();
print($"Max Index: {max.index}\nMax Value: {max.value}");
```

## `MinComponent`

  Returns the minimum component of a vector:

```csharp
var max = transform.position.MinComponent();
print($"Min Index: {max.index}\nMin Value: {max.value}");
```

## `Remap`

Reassigns vector components to a different range.

```csharp
// The Remap method will reassign the vector [0.25, 0.5, 1] to [0.5, 1, 2],
var remapped = new Vector3(0.25f, 0.5f, 1f).Remap(0f, 1f, 0f, 2f);
```

## `Abs`

Returns a vector with absolute components.

```csharp
var absolutePos = transform.position.Abs();
```

## `Negate`

Completely inverts the vector:

```csharp
var fullNegated = transform.position.Negate();
```

## `WithNegate`

Partially inverts a vector:

```csharp
var partialNegated = transform.position.WithNegateXZ();
```

## `Clamp`

  Limits the vector components to the desired values.

```csharp
var clampedPos = transform.position.Clamp(0, 2); // Limit from 0 to 2.
```

## `Clamp01`

  Limits the vector components to values ranging from `0` to `1`.

```csharp
var clampedPos = transform.position.Clamp01(); // Limit from 0 to 1.
```

## `Devide`

Divides the components of one vector into the corresponding components of another.

<aside>
💡 Vector2 actually already supports this division using the `/` operator, but other vector types do not. For identity sake, the `Devide` method has also been added to `Vector2`.

</aside>

```csharp
var devided = transform.position.Divide(new Vector3(0.5f, 2f, 4f));
```

## `IsNaN`

Will check if at least one component of the vector is the value `NaN`:

```csharp
var isNaN = transform.position.IsNaN();
```

## `IsUniform`

Will check if the vector is homogeneous:

```csharp
var isUniform = transform.localScale.IsUniform();
```

## `GetClosestPoint`

Returns the point closest to the vector (used as the position in space) from the specified list.

```csharp
// GetClosestPoint also supports params arrays.
var closest = transform.position.GetClosestPoint(pointsList);
print($"Point: {closest.point}\nIndex: {closest.index}");
```

## `GetClosestPointOnSegment`

Returns the point closest to the vector (used as a position in space) that lies on the specified segment.

```csharp
var closest = transform.position.GetClosestPointOnSegment(start, end);
target.position = closest.point;
```

You can also use the `GetClosestPointOnRay` method to determine the closest point on a ray.

## `GetClosestPointOnRay`

Returns the point closest to the vector (used as a position in space) that lies on the ray.

```csharp
var closest = transform.position.GetClosestPointOnRay(ray);
target.position = closest.point;
```

You can also use the method to determine .

## `EventlyDistributedPointOnCircle`

Use the method to obtain a uniformly distributed point on a circle. It needs to pass three parameters:

- `index` is the index of the point that will end up inside the circle.
- `radius` is the radius of the circle.
- `count` is the total number of points that will be inside the circle, this number must be known in advance.

```csharp
var point = Vector2Extensions.EventlyDistributedPointOnCircle(0, 1f, 10);
```

<img src="https://github.com/KurbanismailovZaur/Extensions/assets/5365111/a5efca23-6ad6-40a0-8873-a8ea3bd6f84f" width="500">

## `EventlyDistributedPointOnSphere`

Use the `Vector3Extensions.EventlyDistributedPointOnSphere` method to get an evenly distributed point on a sphere. It needs to pass three parameters:

- `index` is the index of the point that will end up inside the circle.
- `radius` is the radius of the sphere.
- `count` is the total number of points that will be inside the circle, this number must be known in advance.

```csharp
var point = Vector2Extensions.EventlyDistributedPointOnSphere(0, 1f, 10);
```

## `RandomDeflected`

Returns a vector deviated from its original direction by a random angle. You specify the maximum deflection angle using the parameter in parentheses.

```csharp
// Deflect a maximum of 45 degrees in any direction.
var deflected1 = Vector3.forward.RandomDeflected(45f);

// Offset a maximum of 45 degrees on the x-axis and a maximum of 90 degrees on the y-axis.
var deflected2 = Vector3.forward.RandomDeflected(45f, 90f, Vector3.up);
```

As you can see, you can set different deflection angles on different axes. You also need to convey the direction of the top of the head for the vector, so that it is clear where the `x` and `y` axes are directed.

## `Rotate`

Rotates `Vector2` by the specified angle.

```csharp
var vector = new Vector2(0f, 1f);

// Rotate the vector 90f counterclockwise.
vector = vector.Rotate(90f);
```