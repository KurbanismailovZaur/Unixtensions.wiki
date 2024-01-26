On this page you can familiarize yourself with methods for extending the `Rect` structure.

## `With`

Returns a copy with the value changed. Possible options: `WithCenter`, `WithPosition`, `WithHeight`, `WithWidth`, `WithMax`, `WithMin`, `WithSize`, `WithX`, `WithY`, `WithXMax`, `WithXMin`, `WithYMax` , and `WithYMin`

```csharp
var rect = rectTransform.rect.WithX(0f).WithSize(100f, 100f);
```