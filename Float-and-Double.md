On this page you can familiarize yourself with methods for extending the `float` and `double` structures.

## `Remap`

Will reassign a value in one range to a value in another.

```csharp
var x = 0.25f;
var remapped = x.Remap(0f, 1f, 0f, 2f);
```

## `Approx`

Floating-point numbers are not recommended to be compared rigidly; instead, it is better to use an approximate comparison method, which eliminates possible unpredictable behavior.

```csharp
var x = 1f / 3f;
bool result = x.Approx(0.3333333f);
```

For `double` you can also specify the minimum difference between two numbers that will be used to determine equality:

```csharp
var result1 = 0.3333456789d.Approx(1d / 3d); // false.
var result2 = 0.3333456789d.Approx(1d / 3d, 1E-4); // true.
var result3 = 0.3333456789d.Approx(1d / 3d, 1E-5); // false.
```

In this example, we compare the number `0.3333456789` with `0.3333…` in the period.

By default, if the difference between these numbers is less than `1E-17` (that is, `0.00000000000000001`), for this reason `result1` returns `false`.

In the second option, `result2` returns `true` because the difference between the two numbers is exactly less than `1E-04` (`0.0001`).

In the third option, the difference between the two numbers is `0.00001`, so `result3` will be `false`.