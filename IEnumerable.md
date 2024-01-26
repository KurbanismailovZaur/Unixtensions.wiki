
## `GetRandom`

  Returns a random element.

```csharp
var element = list.GetRandom();
```

## `GetRandoms`

  Returns random elements.

```csharp
var elements = list.GetRandoms(3);
```

## `GetRandomWithProbability`

Will return a random element according to their probabilities. For example, you have an array `words` containing 3 strings `["hello", "bye", "..."]` and let's say you want to get one of them with the following corresponding probabilities `[35%, 50%, 25% ]`. Then you can call the `GetRandomWithProbability` method on them like this:

```csharp
var words = new string[] {"hello", "bye", "..."};

// You can also pass arrays, lists, and others.
var random = words.GetRandomWithProbability(35f, 50f, 25f);

print($"Element: {random.element}\nIndex: {random.index}");
```

## `Shuffled`

Returns a shuffled list.

```csharp
var list = new List<int>() { 0, 1, 2, 3 ,4 ,5};
var shuffled = list.Shuffled(); // Will be mixed.
```

## `Except`

Removes an object from the collection.

```csharp
var listWithoutExcepted = list.Except(someObject);
```

## `ForEach`

Allows you to organize a loop through collection elements.

```csharp
objects.ForEach(o => print(o.name));
```

## `AsString`

Converts any collection to a string in the format `"[1, 2, 3]"`.

```csharp
var array = new int[] { 4, -7, 12, 1, 0 };
print(array.AsString()); // Prints to the console -> [4, -7, 12, 1, 0]
```

## `MinBy`

Finds the minimum element given a selector. Returns a tuple `(index, element)`.

```csharp
var elements = new[] { "abcdef", "abc", "abcd" };
var min = elements.MinBy(s => s.Length);
print(min);
```
<img src="https://github.com/KurbanismailovZaur/Extensions/assets/5365111/5b967a67-bcd8-4dcf-ba3f-d9ea690a7b8f" width="400">

## `MaxBy`

Finds the maximum element given a selector. Returns a tuple `(index, element)`.

```csharp
var elements = new[] { "abcdef", "abc", "abcd" };
var max = elements.MinBy(s => s.Length);
print(max);
```

<img src="https://github.com/KurbanismailovZaur/Extensions/assets/5365111/6e80162b-59e3-459a-9f94-ff30f656917b" width="400">
