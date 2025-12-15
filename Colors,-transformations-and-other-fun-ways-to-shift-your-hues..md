# Color

Color transformations are a somewhat complicated matter, and I won't even pretend to know it well, so to avoid confusion and lower the rate of error, this module contains industry-leading, battle-tested color ops, most of which are ports or baked LUTS. 

## Color spaces

The BackBuffer contains data in an sRGB format in most titles. We recommend the developer to conditionally handle scRGB and other types of HDR data explicitly using [preprocessors](https://github.com/crosire/reshade-shaders/blob/slim/REFERENCE.md#macros). But for simplicity's sake, the header provides you with automagical transformers and getter. Most color space definitions are ported directly from [OpenColorIO](https://github.com/AcademySoftwareFoundation/OpenColorIO). Defined are transformations for:

1. [sRGB](https://www.color.org/chardata/rgb/srgb.xalter)
2. Linear sRGB (identical to sRGB, minus the EOTF, not normalized)
3. [scRGB](https://www.color.org/chardata/rgb/scrgb.xalter)
4. [HDR10 ST2084](https://hdr10plus.org/wp-content/uploads/2024/01/HDR10_Ecosystem_Whitepaper.pdf)
5. [CIE XYZ](https://en.wikipedia.org/wiki/CIE_1931_color_space)
6. [OkLab and OkLCh](https://bottosson.github.io/posts/oklab/)(see link)
7. [ACEScg](https://docs.acescentral.com/encodings/acescg/#naming-convention)

We recommend transforming into a wide-gamut scene-referred space, by first going linear, and then optionally applying one of of the predefined inverse-tonemappers, and transforming into something like ACEScg for general workflows, and OkLab for color processing. Before presenting, the image must be tonemapped, as automatic clamping is hardly useful, and transformed into its native color space. Make sure to mirror the order of operations, essentially keeping track of a transformation "stack".

Keep in mind that mos tonemappers are meant to operate in linear, so apply gamma correction before using them!

## Inverse Tonemapping

Inverse tonemapping serves to attempt to recover game HDR data, or make it up, with an ad-hoc function. We provide a few useful ones:

1. Log exposure // ToDo
2. [Luma-aware Reinhard](https://github.com/yplebedev/UjelFX-ReShade-Effect-Pack-by-BFB/blob/d2e5713343b4f50175f4fd83e2c91a416c379b95/reshade-shaders/Shaders/UjelFX/UjelFX_includes/UjelUtilities.fxh#L58)
3. [Lottes](https://www.shadertoy.com/view/Xdd3Rr)

While extra efforts could be made to match some common operators, it's relatively niche as a use-case.

We also recommend pairing an inverse tonemapper with the same one for tonemapping. This helps protect the image's original contrast, whitepoint and exposure. Strafing off of this general rule may lead to perceptually nicer images, particularly because of the filmic toe. However, this makes things like bloom would now have less consistent results as the added complexity screws with luminance levels.

## Tonemappers

A large collection of tonemappers is provided. This is because for the few times where you will "just tonemap", getting the perfect look for a certain scenario may be desired. Always pair a tonemapper with HDR data! Some tonemappers may take in a specific color space. Failing to transform those correctly will create noticeably incorrect colors.

1. [Luma-aware Reinhard](https://github.com/yplebedev/UjelFX-ReShade-Effect-Pack-by-BFB/blob/d2e5713343b4f50175f4fd83e2c91a416c379b95/reshade-shaders/Shaders/UjelFX/UjelFX_includes/UjelUtilities.fxh#L58)
2. Log exposure // ToDo
3. [Lottes](https://www.shadertoy.com/view/Xdd3Rr)
4. [Legacy Unreal Engine ACES port](https://github.com/yplebedev/UjelFX-ReShade-Effect-Pack-by-BFB/blob/d2e5713343b4f50175f4fd83e2c91a416c379b95/reshade-shaders/Shaders/UjelFX/UjelFX_includes/UjelUtilities.fxh#L74)
5. ACES 2.0 - ToDo, not yet
6. [AgX](https://github.com/sobotka/AgX-S2O3)

And a few planned ones:
7. [GT7](https://blog.selfshadow.com/publications/s2025-shading-course/pdi/supplemental/gt7_tone_mapping.cpp)
8. [Uncharted 2](http://filmicworlds.com/blog/filmic-tonemapping-operators/)

While, when applicable, actual arithmetic transforms are used, in case of specific and complex transforms we bake LUTs from OCIO. This unfortunately incurs a pretty high memory cost.

Despite the inner workings of ACES being ported from UE, the function provided is tweaked to behave more in-line with modern tonemappers, albeit the method is hacky to say the least. To control such behavior, use **sat_preservation and hue_preservation**. It may also be tweaked per parameter, by defining **slope, toe, shoulder, black_c and white_c** with *#define* prior to including the header.

## Docs
Have fun learning the names!

    float3 getAutoLSRGB(float3 BackBufferColor)
    float3 getInverse(float3 ToDisplay)
    float3 getSRGB(float3 linearSRGB)
    float3 getLSRGB(float3 sRGB)
    float3 lin2ok(float3 lsRGB)
    float3 ok2lin(float3 oklab)
    float3 lsrbg2xyz(float3 rgb)
    float3 xyz2lsrgb(float3 xyz)
    float3 xyz2aces2065(float3 xyz)
    float3 aces20652cg(float3 ACES2065_1)
    float3 cg2aces2065(float3 cg)
    float3 aces20652xyz(float3 ACES2065_1)
    float3 xyz2cg(float3 xyz)
    float3 cg2xyz(float3 cg)

## Good Practices

1. Use the simplest and shortest set of transforms unless absolutely necessary
2. Keep all actual internal math in HDR
3. Do color correction in perceptual color spaces
4. Separate luminance and color operations

   4.1 Abuse OkLab
5. Explicitly transform; while automatic methods do exist on the preprocessor base, it's highly **not** recommended to use them for large projects
