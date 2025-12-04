## Abstract

Albedo is, unfortunately, always multiplied with light before being written to the buffer. By employing more heuristics, an implementation *may* define albedo. In the case where it doesn't, it **must** write the **linearized BackBuffer** (linear sRGB) to albedo. Must be stored as RGB10A2. Alpha is unused, but may, for example, be used to differentiate between material classes, or to approximate roughness.
