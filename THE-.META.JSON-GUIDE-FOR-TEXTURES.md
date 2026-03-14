TIMBERBORN MODDING: THE .META.JSON GUIDE FOR TEXTURES

When loading raw assets like PNG or JPG files through Timberborn's native 
modding system, you can control exactly how Unity imports and processes these 
textures without writing any C# code. 

The game uses a file provider that looks for a specific JSON metadata file 
alongside your asset. 

--- NAMING CONVENTION ---
The metadata file must be named exactly as your asset file, with ".meta.json" 
appended to the very end. 

Example:
Asset:      ruler-atlas.png
Meta File:  ruler-atlas.png.meta.json

--- AVAILABLE PROPERTIES ---
Based on the game's internal ModTextureSettingLoader, here are all the 
properties you can define in your JSON. All properties are optional.

Shortcuts / Presets:
"isSprite" (boolean) 
  - If true, automatically disables mipmap generation and sets the wrap 
    mode to 'Clamp'. Perfect for UI elements and 2D sprites.
"isNormalMap" (boolean)
  - If true, automatically sets the color space to linear.

Texture Quality & Mipmaps:
"ignoreMipmapLimits" (boolean)
  - If true, forces Unity to ignore the player's global graphics settings 
    (Texture Quality). Prevents the texture from becoming blurry on "Low" 
    settings. Highly recommended for UI and crisp overlays (like rulers).
"generateMipmap" (boolean)
  - Overrides mipmap generation. Defaults to true internally unless isSprite 
    is used.
"mipmapCount" (integer)
  - Explicitly defines how many mipmaps to generate.
"anisoLevel" (integer)
  - Sets the Anisotropic filtering level (defaults to 16 internally).

Filtering & Wrapping:
"filterMode" (string)
  - Determines how pixels are smoothed when scaled or rotated.
  - Accepted Unity Values: "Point" (pixelated/crisp), "Bilinear", "Trilinear".
"wrapMode" (string)
  - Determines how the texture behaves when UV coordinates exceed 0-1.
  - Accepted Unity Values: "Repeat", "Clamp", "Mirror", "MirrorOnce".

Format & Sizing:
"textureFormat" (string)
  - The internal format Unity should use. 
  - Accepted Unity Values: "RGBA32", "DXT1", "DXT5", "RGB24", etc.
"linear" (boolean)
  - Forces the texture to be read in linear color space instead of sRGB.
"width" (integer) & "height" (integer)
  - Explicitly sets the resolution. Note: You must provide BOTH width and 
    height for the game to apply them.

--- EXAMPLE FILE ---
If you have a UI atlas that needs to stay crisp at all times and not wrap 
around the edges, your `ruler-atlas.png.meta.json` would look like this:

```
{
  "isSprite": true,
  "ignoreMipmapLimits": true,
  "filterMode": "Bilinear",
  "textureFormat": "RGBA32"
}
```