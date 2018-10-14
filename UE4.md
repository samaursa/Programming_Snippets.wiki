# Graphics

## No support for *discard* 

As of Sep 30, 2018 UE4 does not support the `discard` keyword when creating custom material shaders.

## Loop unrolling issues in HLSL

The following code (the variant of which works in `GLSL`) does not work due to the branch in the loop.

```hlsl
const float layerDepth = 1.0 / numLayers;

const float2 p = viewDir.xy * heightScale;
const float2 deltaTexCoords = p / numLayers;

float2 currentTexCoords = texCoords;
float  currentDepthMapValue = Texture2DSample(depthMap, depthMapSampler, currentTexCoords).r;

for (float currentLayerDepth = 0.0; currentLayerDepth <= 1.0;)
{
    currentTexCoords = currentTexCoords - deltaTexCoords;
    currentDepthMapValue = Texture2DSample(depthMap, depthMapSampler, currentTexCoords).r;
    
    // UE4 and/or HLSL does not like branching
    if (currentLayerDepth >= currentDepthMapValue)
    {
        break;
    }

    currentLayerDepth = currentLayerDepth + layerDepth;
}

return currentTexCoords;
```

The compiler error generated is:
> warning X3570: gradient instruction used in a loop with varying iteration, forcing loop to unroll
> error X3511: unable to unroll loop, loop does not appear to terminate in a timely manner

The **solution** is to use `SampleGrad`, however it doesn't seem to work as expected.

## Custom Node in Shader Editor Compilation Errors
> Oct 14, 2018

UE4's support of their _Custom Node_ in the shader pipeline is not yet mature. Consequently, the error messages (which need to be enabled explicitly by setting `r.ShaderDevelopmentMode=1`) do not display the line number:

![](https://github.com/samaursa/Programming_Snippets/blob/master/images/ue4_custom_node_shader_error.png)

## Custom Node in Shader Editor may cause an UE4 Editor Crash
> Oct 14, 2018

If the custom node has some error in the loop, it is possible to crash the editor. This might be obvious in hindsight, however one _would_ expect the editor to run the material in a sandbox and let the user know about a faulty custom node.