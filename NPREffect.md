|[[DirectXTK]]|[[Effects]]|
|---|---|

**NPREffect** implements *non-photorealistic rendering* techniques such as [cel shading](https://en.wikipedia.org/wiki/Cel_shading), [Gooch shading](https://en.wikipedia.org/wiki/Gooch_shading), and MatCap (material capture) rendering. It provides an optional rim-lighting Fresnel effect for cel and Gooch shading modes.

**SkinnedNPREffect** extends *NPREffect* to support vertex skinning. The skinned effect does not support per-vertex colors or GPU instancing. Texturing is always enabled for the skinned effect as well.

See also [[NPREffectFactory|EffectFactory]]

![NPR effect](https://github.com/Microsoft/DirectXTK12/wiki/images/npreffect.png)

```mermaid
classDiagram
class EffectFlags{
    <<enumeration>>
    Texture
    VertexColor
    BiasedVertexNormals
    Instancing
}
class IEffect{
    <<Interface>>
    +Apply()
}
class IEffectMatrices{
    <<Interface>>
    +SetWorld()
    +SetView()
    +SetProjection()
    +SetMatrices()
}
class IEffectLights{
    <<Interface>>
    +SetLightDirection()
    +EnableDefaultLighting()
}
class NPREffect{
    +SetAlpha()
    +SetDiffuseColor()
    +SetSpecularColor()
    +SetSpecularThreshold()
    +SetCelShaderBands()
    +SetGoochCoolColor()
    +SetGoochWarmColor()
    +SetRimLightingColor()
}
NPREffect--|> IEffect
NPREffect--|> IEffectMatrices
NPREffect--|> IEffectLights
class IEffectSkinning{
    <<Interface>>
    +SetBoneTransforms()
    +ResetBoneTransforms()
}
class SkinnedNPREffect
NPREffect <|-- SkinnedNPREffect
SkinnedNPREffect --|> IEffectSkinning
```

```cpp
class DirectX::NPREffect :
    public DirectX::IEffect,
    public DirectX::IEffectMatrices,
    public DirectX::IEffectLights
```

```cpp
class DirectX::SkinnedNPREffect :
    public DirectX::NPREffect,
    public DirectX::IEffectSkinning
```

# Header
```cpp
#include <Effects.h>
```

# Initialization
Construction requires a Direct3D 12 device, optional effect flags, and [[state description|EffectPipelineStateDescription]]:

```cpp
std::unique_ptr<NPREffect> effect;

RenderTargetState rtState(m_deviceResources->GetBackBufferFormat(),
    m_deviceResources->GetDepthBufferFormat());

EffectPipelineStateDescription pd(
    &InputLayout,
    CommonStates::Opaque,
    CommonStates::DepthDefault,
    CommonStates::CullCounterClockwise,
    rtState);

effect = std::make_unique<NPREffect>(device, EffectFlags::None, pd);
```

```cpp
std::unique_ptr<SkinnedNPREffect> effect;
effect = std::make_unique<SkinnedNPREffect>(device, EffectFlags::None, pd);
```

For exception safety, it is recommended you make use of the C++ [RAII](https://wikipedia.org/wiki/Resource_Acquisition_Is_Initialization) pattern and use a ``std::unique_ptr`` or ``std::shared_ptr``

The constructor takes an additional defaulted parameter which controls the specific shader to use:

<table>
 <tr>
 <td>Mode_Cel</td><td>Cel shading (a.k.a. toon shading)</td>
 </tr>
 <tr>
 <td>Mode_Gooch</td><td>Gooch shading (warm/cool technical illustration)</td>
 </tr>
 <tr>
 <td>Mode_MatCap</td><td>Material capture rendering (lit-sphere texture)</td>
 </tr>
</table>

```cpp
NPREffect(ID3D12Device* device, uint32_t effectFlags,
    const EffectPipelineStateDescription& pipelineDescription,
    Mode nprMode = Mode_Cel);
```

```cpp
SkinnedNPREffect(ID3D12Device* device, uint32_t effectFlags,
    const EffectPipelineStateDescription& pipelineDescription,
    Mode nprMode = Mode_Cel);
```

# Interfaces
NPREffect supports [[IEffect]], [[IEffectMatrices]], and [[IEffectLights]].

Lighting is always enabled and `MaxDirectionalLights` is 1.

SkinnedNPREffect also supports [[IEffectSkinning]]

# Input layout
This effect requires ``SV_Position``, ``NORMAL``, ``COLOR`` if per-vertex colors are enabled (``EffectFlags::VertexColor``), and  ``TEXCOORD0`` if texturing is enabled (``EffectFlags::Texture``) or the mode is set to `Mode_MatCap`.

If instancing is enabled (``EffectFlags::Instancing``), this effect also requires these vertex elements:

```
"InstMatrix", 0, DXGI_FORMAT_R32G32B32A32_FLOAT
"InstMatrix", 1, DXGI_FORMAT_R32G32B32A32_FLOAT
"InstMatrix", 2, DXGI_FORMAT_R32G32B32A32_FLOAT
```

If skinning is used, the vertex layout requires ``BLENDINDICES`` and ``BLENDWEIGHT``.

# Properties

* **SetDiffuseColor**: Sets the diffuse color of the effect. Defaults to white (1,1,1). Alpha channel (.w component) is ignored.

* **SetSpecularColor**: Sets the specular color of the effect. Defaults to white (1,1,1).

* **SetSpecularThreshold**: Sets the specular threshold and smoothing value for the effect. Both values must be in the 0 to 1 range. _Note that this is a linear value between 0 and 1 and not a Phong power value_.

* **DisableSpecular**: Disables the specular lighting for the effect.

* **SetAlpha**: Sets the alpha (transparency) of the effect. Defaults to 1 (fully opaque). This value is also used for binning opaque vs. transparent geometry.

* **SetColorAndAlpha**: Sets the diffuse color of the effect and the alpha (transparency).

* **SetTexture**: Associates a texture and sampler descriptor with the effect. Must have used ``EffectFlags::Texture`` to enable texturing. Can optionally include an alpha channel as well.

## Cel/toon shading

* **SetCelShaderBands**: Sets the number of cel bands when rendering. Defaults to 4.

## Gooch shading

* **SetGoochCoolColor**: Sets the 'cool' color for Gooch shading and *alpha* weight.

* **SetGoochWarmColor**: Sets the 'warm' color for Gooch shading and *beta* weight.

## MatCap rendering

* **SetMatCap**: Sets the material capture (matcap) texture to use when rendering in this mode. Uses the same texture coordinates as texturing (i.e. ``TEXCOORD0``). It optionally takes a sampler, but it is the same sampler as the base texture (i.e. there's only one sampler used by this effect).

## RimLighting

* **SetRimLightingColor**: Sets the rim-lighting color. Defaults to black (0,0,0).

* **SetRimLightingPower**: Sets the rim-lighting power. Defaults to 4.

* **SetRimLightingIntensity**: Sets a multiplier for the rim-lighting effect in the range of 0 to 1. Defaults to 0.75.

* **SetRimLightingRange**: Sets the rim-lighting range between 0 and 1. Defaults to [0.2, 0.6].

* **DisableRimLighting**: Disables the rim-lighting effect.

> Applies to both Cel/toon and Gooch shading, but not MatCap.

# Exceptions

The ctor can throw ``std::bad_alloc`` or `std::invalid_argument`.

``Apply`` can throw ``std::runtime_error`` for if there's no texture or sampler set and texturing/matcap is enabled.

The methods `SetSpecularThreshold`, `SetCelShaderBands`, `SetRimLightingIntensity`, `SetRimLightingRange` can throw `std::invalid_argument`, 

The other property methods of this implementation do not throw C++ exceptions.

# Remarks

The ``EffectFlags::Lighting`` and ``EffectsFlags::PerPixelLighting`` are always enabled for these effects, so use or absence of these flags is ignored.

For *SkinnedNPREffect* ``EffectFlags::Texture`` is always enabled as well.

The ``EffectFlags::BiasedVertexNormals`` is supported by this effect. This flag should be used if the vertex data contains normals encoded as biased data such as ``DXGI_FORMAT_R10G10B10A2_UNORM``.

``EffectFlags::Fog`` is not supported by this effect.

The cel and Gooch shading always uses 1 directional light, and material capture lighting all comes from the matcap texture.

`SetAmbientLightColor`, `SetLightEnabled`, `SetLightDiffuseColor`, and `SetLightSpecularColor` are not implemented by this effect.

For *SkinnedNPREffect*, use of ``EffectFlags::VertexColor`` and ``EffectFlags::Instancing`` will generate a C++ exception.

This skinned effect always performs texturing, so if 'untextured' diffuse rendering is desired you must provide a [1x1 texture](https://github.com/Microsoft/DirectXTK/wiki/media/default.dds) with white (1,1,1,1).

# Further reading

[Unity Shaders|MatCap casestudy](https://thecuttlefish.github.io/matcap.html)   
[MatCap Library on GitHub](https://github.com/nidorx/matcaps)

