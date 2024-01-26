On this page you can familiarize yourself with methods for extending the `IComparable` interface.

## `IsBetween`

Determines whether this object is between two specified other objects or not.

```csharp
var x = 0.5f;
if (x.IsBetween(0f, 1f))
{
//...
}
```