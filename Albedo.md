## Abstract

Albedo is, unfortunately, always multiplied with light before being written to the buffer. By employing more heuristics, an implementation *may* define albedo. In the case where it doesn't, it **must** write the **linearized BackBuffer** (linear sRGB) to albedo. Must be stored as RGB10A2. Alpha is unused, but may, for example, be used to differentiate between material classes, or to approximate roughness.

## Docs

	texture tAlbedo { RES(1); Format = RGB10A2; };
	sampler sAlbedo { Texture = tAlbedo; };
    float3 getAlbedo(float2 uv)

## Good practices

1. Be conservative when using albedo. Overbrightening of shadows isn’t as safe as energy loss in shadows.
2. Use local operators for brightening shadows.
3. Use conservative saturation for shadows.