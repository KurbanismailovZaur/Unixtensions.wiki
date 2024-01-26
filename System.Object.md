On this page you can familiarize yourself with the extension methods of the `System.Object` class.

## `EqualsToAll`

Determines equality to all objects from the specified list of objects.

```csharp
var values = new int[] { 0, 1, 2, 3, 4 };
var x = 1;

if (x.EqualsToAll(values)) { ... } // false
```

## `EqualsToAny`

Determines equality to at least one of the specified list of objects.

```csharp
var values = new int[] { 0, 1, 2, 3, 4 };
var x = 1;

if (x.EqualsToAny(values)) { ... } // true
```