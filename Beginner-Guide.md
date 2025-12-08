# Getting started

Welcome to your first OpenRSF shader adventure! This tutorial won’t cover the very, very basics of GP and ReShade, so please check in with officially bundled ReShade shaders (note; not the installer shaders, but the official ones such as DisplayDepth)

## Testing install; Albedo

To start off, create a new *.fx* file in some searched path as you would usually. Then, simply include the header provided by the repo. You may redistribute it alongside any of your projects, free of charge. You may, although probably shouldn't, modify it! 

Make sure you do **not** include *ReShade.fxh* in your project, as it is part of ORSF's includes!

To test it, simply enable an implementation before, and try using a getter for albedo. If you get something that looks like albedo, then congrats, it works.

<img width="1911" height="1183" alt="image" src="https://github.com/user-attachments/assets/b713126c-699a-48eb-a1c1-193ff920d668" />

If not, troubleshoot by reloading shaders, looking at the texture raw in statistics or otherwise, double check your paths. If all fails, feel free to ask for help on my discord server (linked in readme).

## Testing motion vectors

Motion vectors allow us to reuse previous frame data, even in motion. However, since we don’t have generic access to per-object or even camera motion since the advent of non-FFP games, the vectors much be generated. They are inherently imprecise and slow. Let’s run a very barebones test with a single-pass “TAA”.

Start off by creating and binding a basic pixel shader. We will read and write to and from the BackBuffer. 

    void main(float4 vpos : SV_POSITION, float2 uv : TEXCOORD, out float3 mainOut)//…

    pass Main {
        VertexShader = PostProcessVS;
        PixelShader = main;
    }

Let’s also declare a fullscreen RGBA8 texture, and a sampler to sample from it.

    texture tHistory { Width=BUFFER_WIDTH; Height=BUFFER_HEIGHT; Format=RGBA8; };
    sampler sHistory { Texture=tHistory; };

Then similarly we create another pass. In our main pass, we sample from sHistory, and lerp with the BackBuffer. We then write the result to the BackBuffer. The second pass is a swap; we get the current BackBuffer, and write it to tHistory. Please note that the weight *generally* needs to be really high, at least 0.7 on the lower end, up to 0.99 on the higher. We take that number, and multiply it by the result of blue channel of our MV:
    mainOut = lerp(BackBufferNow, history, 0.8 * mv.z);

If you succeed, you will get a smeary in motion version of your image. You should also notice that you don’t ghost over geometric edges, and disocclusions and previously out of screen space information doesn’t stick around. Let’s now fix the ghosting. Where you’re sampling the history, simply add mv.xy to your sampling routine.

If you succeed, you should now have a relatively sharp in motion effect, as we are now properly rejecting history. However, some ghosting will still be present, as implementations are likely not running geometric tests for rejection.

**Why is this useful? Clearly we can’t actually “anti-alias” the image?** Imagine we are trying to approximate an integral with Monté-Carlo. If every pixel is calculating its own, independent estimate, we get noise. Noise in the final image is rarely desired, so we need to filter it out. The simplest way is to employ spatial filters; because similar data lies next to each other, we can essentially blur the image, lowering the error, at the cost of sharpness. This sharpness tradeoff isn’t ideal, but thankfully, the temporal filter helps a ton with that. By using the history from the previous frames, we essentially accumulate many estimates. If the estimation is uncorrelated and unbiased, we approach a better estimate of an integral. Grading how much better we can get is a bit hard, however. But it can launch the quality of certain traditionally slow effects into the stratosphere.

## Testing geometry
The primary thing we need to test is the availability and correctness of position. First, set up the depth buffer. Ensure it’s correct using DisplayDepth. Close up stuff should be black, distant whiter. Floors should be green. If you see bands, try flipping log depth. Lastly, the edges should line up with the image edges.

Let’s jump into our testing shader again. Start off by decoding and outputting normals, but remap -1:1 to 0:1. If you set everything up correctly, you may notice that your floor is pink, and ceilings green. This lines up with the standard. 

Let’s now output position. You should see a cross in the center of your screen cutting through. The cross should get sharper further away. From there, apply common sense and try some transforms, and see if they check out.