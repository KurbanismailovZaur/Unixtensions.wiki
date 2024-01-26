On this page you can familiarize yourself with the methods for extending the `IList` interface.

## `Pop`

Retrieves an element from a list. You can retrieve multiple items at once.

```csharp
var popped = list.Pop(4); // Retrieved the element at index 4.
```

## `PopRandom`

Retrieves a random element from the list.

```csharp
var popped = list.PopRandom(); // Retrieved a random element.
```

## `PopRandoms`

Retrieves random elements from a list.

```csharp
var popped = list.PopRandoms(2); // Extracted 2 random elements.
```

## `PopRandomWithProbability`

Retrieves a random element based on probabilities. In the example below:

- The value `1` will be rolled with a probability of `50%`.
- The value `2` will be rolled with a probability of `30%`.
- The value `3` will be rolled with a probability of `20%`.

```csharp
var list = new List<int>() { 1, 2, 3 };
var popped = list.PopRandomWithProbability(50f, 30f, 20f);

print($"Element: {popped.element}\nIndex: {popped.index}");
```

## `RemoveRange`

Removes all elements starting at the specified index.

```csharp
list.RemoveRange(3); //Deletes starting from index 3 and ending.
```

## `Shuffle`

Arranges the elements of the list.

```csharp
var list = new List<int>() { 1, 2, 3, 4, 5 };
list.Shuffle();
```

## `Swap`

Swaps two elements.

```csharp
var list = new List<int>() { 1, 2, 3, 4, 5 };
list.Swap(0, 3); // [4, 2, 3, 1, 5].
```