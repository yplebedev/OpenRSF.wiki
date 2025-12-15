## Abstract

Since ReShade doesn't come with a math library, some constants have been header-defined. Constants are defined in ALL_CAPS_SNAKE, with the const keyword where possible. Hash-defs tend to have hard-to-debug issues, so this is entirely for stability's sake.

We also include precomputed gaussian weights and offsets in 
1. 3x3
2. 5x5
3. 7x7

windows. The values must be normalized for energy conservation and preservation.

Uniforms are generally reserved for... uniform stuff. For future support, things like FOV are defined as one. This is done in order so that an addon may _force_ a certain value, but it defaults (in this case to 90). Uniforms share the naming convention for constants.

These uniforms must be hidden from UI to avoid undebuggable user error.

FOV is to be provided in radians. Mostly to save a few ops here and there.

## Constants

1. PI
2. TWO_PI
3. HALF_PI
4. GAUSS_3
5. GAUSS_5
6. GAUSS_7

## Uniforms

1. FOV = HALF_PI