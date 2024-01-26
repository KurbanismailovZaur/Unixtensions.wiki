On this page you can familiarize yourself with the extension methods of the `RenderTexture` class.

## `ToTexture2D`

Retrieves a texture from `RenderTexture`.

```csharp
var texture = renderTexture.ToTexture2D(TextureFormat.ARGB32);
```

## `ToSprite`

Retrieves a sprite from the `RenderTexture`.

```csharp
image.sprite = renderTexture.ToSprite(TextureFormat.ARGB32);
```

## `WriteToTexture2D`

Will update an existing texture to match the image in `RenderTexture`.

```csharp
renderTexture.WriteToTexture2D(texture);
```

## `WriteToSprite`

Will update an existing sprite to match the image in the `RenderTexture`.

```csharp
renderTexture.WriteToSprite(sprite);
```