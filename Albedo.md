## Abstract

Albedo is, unfortunately, always multiplied with light before being written to the buffer. By employing more heuristics, an implementation *may* define albedo. In the case where it doesn't, it **must** write the **linearized BackBuffer** to albedo. Must be stored as RGB10A2. Alpha is unused, but may, for example, be used to differentiate between material classes, or to approximate roughness. Color space is to be Rec.709

## Good practices

1. Be conservative when using albedo. Oversaturation of shadows isn’t as safe as energy loss.
2. Use local operators.
3. Use conservative saturation, especially outside of midtones.