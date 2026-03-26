## Abstract

ReShade provides two outputs for us developers:

1. Back Buffer
2. Linearized depth

The backbuffer is simply the back of the buffer, or what the game is currently drawing onto. It is picked up quite late in the process, and as such may contain things like UI, fog, particles etc. This is somewhat limiting, and very little can be done about it. Game-specific addons may be used to pick up and draw to an earlier buffer, but [REST](https://github.com/4lex4nder/ReshadeEffectShaderToggler) is a popular somewhat-universal solution. UI detection and fog accounting is recommended for depth-based shaders.

Depth is provided in a linearized format. Correct setup of the global preproc guarantees its linearity, invertedness and even it being not upside-down. A header then passes the relevant data to our shaders.

The position is reconstructed from depth. We define the coordinate space as a sensible for screen-space one; Y points down, X, right and Z forward.

Normals are implementation-defined but they much conform to the coordinate space.

## Format
Depth is to be stored in a 16-bit ([R16](https://github.com/crosire/reshade-shaders/blob/slim/REFERENCE.md#reshade-fx-allows-semantics-to-be-used-on-texture-declarations-this-is-used-to-request-special-textures)) texture.

Normals are to be stored in a 16-bit (RG16) texture using octahedral encoding (encode and decode functions provided by header).