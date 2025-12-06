## Abstract

ReShade provides two outputs for us developers:

1. Back Buffer
2. Linearized depth

The backbuffer is simply the back of the buffer, or what the game is currently drawing onto. It is picked up quite late in the process, and as such may contain things like UI, fog, particles etc. This is somewhat limiting, and very little can be done about it. Game-specific addons may be used to pick up and draw to an earlier buffer, but [REST](https://github.com/4lex4nder/ReshadeEffectShaderToggler) is a popular somewhat-universal solution. UI detection and fog accounting is recommended for depth-based shaders.

Depth is provided in a linearized format. Correct setup of the global preproc guarantees its linearity, invertedness and even it being not upside-down. A header then passes the relevant data to our shaders.

The position may be inferred from the depth. The standard defines two transformations: a correct one, that inverts the view and clip matricies from the FOV and resolution, respectively, and, a simple and fast one, that linearly scales the UV by depth. Please note that the transformation matricies must be stored as uniforms. We define the coordinate space as a sensible for screen-space one; Y points down, X, right and Z forward.

[Normals are curiosly missing](https://wickedengine.net/2019/09/improved-normal-reconstruction-from-depth/). However, since the world transformation exists, we may infer an inherently imprecise view-space normal by using the depth from 5 fragments forming a "+" sign. We use a total of **5** for any time we need precision, but we may get away with **3** when it is not required.

## Format
Depth is to be stored in a 16-bit ([R16](https://github.com/crosire/reshade-shaders/blob/slim/REFERENCE.md#reshade-fx-allows-semantics-to-be-used-on-texture-declarations-this-is-used-to-request-special-textures)) texture.

Normals are to be stored in a 16-bit (RG16) texture, with optionally lower-precision quality levels. Normals must be encoded using [octaheral encoding](https://knarkowicz.wordpress.com/2014/04/16/octahedron-normal-vector-encoding/).

As performance of techniques like GI is important, the header provides as way to sample lower quality levels of depth and normals. The first four levels must be of software type (where depth must be a minimum in a 2x2 block of pixels), and the last level providing three more mipmaps. The same goes for normals, but the exact way the software mips are calculated are undefined. The header from there does a super simple branch OP to sample different textures on-demand.

    if (x) {
        return tex2Dlod(sampler, float4(uv, 0., 0.)) 
    } else if (y) { return tex2Dlod(lowerQuality..... // fugly, hide away!



## Filtered Normals

The normals as generated from depth lack geometric detail that games might inherently have. Whatever the implementation is for the game, the end result is a shaded fragment. By employing a set of heuristics (i.e., crevices are dark and the all detail is limited to high-frequency only), implementations may compute an approximation, helping the look of otherwise flat surfaces. We define two types a filtering; the first one is smoothing (large-scale edge-aware filter), and textured, which adds detail from the BackBuffer into normals.

## Docs
### Depth
    texture tDepth0 { RES(1); Format = R16; };
	sampler sDepth0 { Texture = tDepth0; };
	
	texture tDepth1 { RES(2); Format = R16; };
	sampler sDepth1 { Texture = tDepth1; };
	
	texture tDepth2 { RES(4); Format = R16; MipLevels = 4; };
	sampler sDepth2 { Texture = tDepth2; MinLOD = 0.0f; MaxLOD = 1000.0f; };

### Normals

    texture tSmoothN { RES(1); Format = RG16; };
	sampler sSmoothN { Texture = tSmoothN; };
	
	texture tTexN { RES(1); Format = RG16; };
	sampler sTexN { Texture = tTexN; };
	
	texture tNormal0 { RES(1); Format = RG16; };
	sampler sNormal0 { Texture = tNormal0; };
	
	texture tNormal1 { RES(2); Format = RG16; };
	sampler sNormal1 { Texture = tNormal1; };
	
	texture tNormal2 { RES(4); Format = RG16; MipLevels = 4; };
	sampler sNormal2 { Texture = tNormal2; MinLOD = 0.0f; MaxLOD = 1000.0f; };