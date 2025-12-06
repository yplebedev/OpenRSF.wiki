## Abstract

Motion vectors must store the UV offset of a fragment between the previous frame, essentially minimizing the following:

    float x = abs(tex2D(prev, uv + mv) - tex2D(cur, uv));

The way optical flow is done is entirely up to the implementation but, they must be stored as RGBA16F. The R and G must store u and v delta motion, the B must store *some* disocclusion/error mask. It doesn't have to be complex, and yet again, it's up to the implementation to define. The alpha is a freebie; it's usually should be filled with 1.0, as it helps debugging. If no motion is provided, most shaders that use it will break. But in place you may simply fill it with 0s, and just have a really good confidence metric. 

Please keep in mind that _real-time_ optical flow is largely [Jak0bW's work](https://github.com/JakobPCoder).

## Docs

    texture tMotion { RES(1); Format = RGBA16F; };
    sampler sMotion { Texture = tMotion; };
	

## Good practices

1. Subpixel flow generation isn’t mandatory, but is highly advised for TAA support
2. On use, rejection masks may have to be expanded by one pixel.

