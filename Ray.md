On this page you can familiarize yourself with methods for extending the `Ray` structure.

## `Reversed`

Returns the return ray. As a parameter, you must specify the distance from which the beam begins to “fly” back. This distance is measured from the origin of the original beam.

```csharp
// We get a return beam, the beginning of which begins at 10 meters along the original beam.
var reversed = ray.Reversed(10f);

// We get a return ray, the beginning of which starts from conditional infinity along the original ray.
var reversed = ray.Reversed(float.MaxValue);
```

## `RandomDeflected`

Returns a ray deviated from its original direction by a random angle.

```csharp
var ray = new Ray(Vector3.zero, Vector3.forward);
            
// Deflect a maximum of 45 degrees in any direction.
var deflected1 = ray.RandomDeflected(45f);

// Offset a maximum of 45 degrees on the x-axis and a maximum of 90 degrees on the y-axis.
var deflected2 = ray.RandomDeflected(45f, 90f, Vector3.up);
```

As you can see, you can set different deflection angles on different axes. You also need to convey the direction of the top of the beam so that it is clear where the `x` and `y` axes are directed.