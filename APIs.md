**Do not use old APIs.** Force the use of wrappers where applicable. Recommendations include [DXVK](https://github.com/doitsujin/dxvk) and [dgVoodoo2](https://dege.freeweb.hu/dgVoodoo2/). **DX9** and **OpenGL** are **unsupported** by the standard, but *may* be defined and still _somewhat_-supported by implementations.
 
The rationale here is that old APIs simply have atrocious limits on things like texture objects, lacking bitwise operations and compute shaders. Compute shaders aren't really required or even advised for most performant code that one may create; in fact avoiding it incurs a horrendous additional code bloat and a few headaches. 

The following APIs *must* be supported!
  1. DX10/12/12
  2. Vulkan