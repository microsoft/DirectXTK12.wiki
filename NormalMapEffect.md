|[[DirectXTK]]|[[Effects]]|
|---|---|

**NormalMapEffect** effect extends [[BasicEffect]] to support normal-mapping and an optional specular map. It supports texture mapping, vertex coloring, directional per-pixel lighting, fog, and GPU instancing.

**SkinnedNormalMapEffect** extends *NormalMapEffect* to support vertex skinning. The skinned effect does not support per-vertex colors or GPU instancing.

See also [[Effects]]

**Related tutorials:** [[Using advanced shaders]], [[Multistream rendering and instancing]]

```mermaid
classDiagram
class EffectFlags{
    <<enumeration>>
    Fog
    VertexColor
    BiasedVertexNormals 
    Instancing
    Specular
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
    +SetAmbientLightColor()
    +SetLightEnabled()
    +SetLightDirection()
    +SetLightDiffuseColor()
    +SetLightSpecularColor()
    +EnableDefaultLighting()
}
class IEffectFog{
    <<Interface>>
    +SetFogStart()
    +SetFogEnd()
    +SetFogColor()
}
class NormalMapEffect{
    +SetDiffuseColor()
    +SetEmissiveColor()
    +SetSpecularColor()
    +SetSpecularPower()
    +DisableSpecular()
    +SetAlpha()
    +SetColorAndAlpha()
    +SetTexture()
    +SetNormalTexture()
    +SetSpecularTexture()
}
NormalMapEffect .. EffectFlags
NormalMapEffect--|> IEffect
NormalMapEffect --|> IEffectMatrices
NormalMapEffect --|> IEffectLights
NormalMapEffect --|> IEffectFog
class IEffectSkinning{
    <<Interface>>
    +SetBoneTransforms()
    +ResetBoneTransforms()
}
class SkinnedNormalMapEffect
NormalMapEffect <|-- SkinnedNormalMapEffect 
SkinnedNormalMapEffect --|> IEffectSkinning
```

```cpp
class DirectX::NormalMapEffect :
    public DirectX::IEffect,
    public DirectX::IEffectMatrices,
    public DirectX::IEffectLights,
    public DirectX::IEffectFog
```

```cpp
class DirectX::SkinnedNormalMapEffect :
    public DirectX::NormalMapEffect,
    public DirectX::IEffectSkinning
```

# Header
```cpp
#include <Effects.h>
```

# Initialization
Construction requires a Direct3D 12 device, optional effect flags, and [[state description|EffectPipelineStateDescription]]:

```cpp
std::unique_ptr<NormalMapEffect> effect;

RenderTargetState rtState(m_deviceResources->GetBackBufferFormat(),
    m_deviceResources->GetDepthBufferFormat());

EffectPipelineStateDescription pd(
    &InputLayout,
    CommonStates::Opaque,
    CommonStates::DepthDefault,
    CommonStates::CullCounterClockwise,
    rtState);

effect = std::make_unique<NormalMapEffect>(device, EffectFlags::Specular, pd);
```

```cpp
std::unique_ptr<SkinnedNormalMapEffect> effect;
effect = std::make_unique<SkinnedNormalMapEffect>(device, EffectFlags::Specular, pd);
```

In addition to the usual effect flags, this effect also supports ``EffectFlags::Specular``.

For exception safety, it is recommended you make use of the C++ [RAII](https://wikipedia.org/wiki/Resource_Acquisition_Is_Initialization) pattern and use a ``std::unique_ptr`` or ``std::shared_ptr``

> Older versions of the library used ``, bool specularMap = true);`` as the final parameter to the ctor. This is now replaced with an ``EffectFlags``. To get the equivalent of the old ctor defaults, use ``EffectFlags::Specular``.

# Interfaces

NormalMapEffect supports [[IEffect]], [[IEffectMatrices]], [[IEffectLights]], and [[IEffectFog]]. ``EffectFlags::Fog`` is required to enable fogging.

SkinnedNormalMapEffect also supports [[IEffectSkinning]]

# Input layout
This effect requires ``SV_Position``, ``NORMAL``, and ``TEXCOORD0``. If per-vertex colors are enabled (``EffectFlags::VertexColor``), it also requires ``COLOR``.

If instancing is enabled (``EffectFlags::Instancing``), this effect also requires these vertex elements:

```
"InstMatrix",  0, DXGI_FORMAT_R32G32B32A32_FLOAT
"InstMatrix",  1, DXGI_FORMAT_R32G32B32A32_FLOAT
"InstMatrix",  2, DXGI_FORMAT_R32G32B32A32_FLOAT
```

If skinning is used, the vertex layout requires ``BLENDINDICES`` and ``BLENDWEIGHT``.

# Properties

* **SetDiffuseColor**: Sets the diffuse color of the effect. Defaults to white (1,1,1). Alpha channel (.w component) is ignored.

* **SetEmissiveColor**: Sets the emissive color of the effect. Defaults to black (0,0,0).

* **SetSpecularColor**: Sets the specular color of the effect. Defaults to white (1,1,1).

* **SetSpecularPower**: Sets the specular power of the effect. Defaults to 16. _Settings power to 0 can cause strange rendering artifacts._

* **DisableSpecular**: Disables the specular lighting for the effect. Sets the color to black (0,0,0) and power to 1.

* **SetAlpha**: Sets the alpha (transparency) of the effect. Defaults to 1 (fully opaque). This value is also used for binning opaque vs. transparent geometry.

* **SetColorAndAlpha**: Sets the diffuse color of the effect and the alpha (transparency).

* **SetTexture**: Associates a diffuse/albedo texture and sampler descriptor with the effect. Can optionally include an alpha channel as well.

* **SetNormalTexture**: Associates a normal map texture for the effect. Uses the same sampler as **SetTexture**.

* **SetSpecularTexture**: Associates a specular texture with the effect. Uses the same sampler as **SetTexture**. Requires ``EffectFlags::Specular`` be set in the constructor, otherwise it is ignored.

# Exceptions

The ctor can throw ``std::bad_alloc`` or ``std::invalid_argument``.

``Apply`` can throw ``std::runtime_error`` for if there's no texture or sampler set.

The methods ``SetLightEnabled``, ``SetLightDirection``, ``SetLightDiffuseColor``, ``SetLightSpecularColor``, and ``SetBoneTransforms`` can throw ``std::invalid_argument``.

The other property methods of this implementation do not throw C++ exceptions.

# Normal maps
The normal-mapping textures used by this effect are tangent-space normal maps as opposed to object-space normal maps.

The normal map textures used by this effect are assumed to be ``_UNORM`` formats and therefore encoded using the 'x2 bias' model, i.e. the normal component's value range of -1 to +1 have been converted to 0 to +1. This is a simple encoding that is commonly used for normal texture maps since most file image formats don't support negative numbers. The conversion back to signed values is handled internally in the shader code.

The red (x) and green (y) channels are loaded from the texture, but blue (z) and alpha (w) channels are unused. The shader reconstructs the z component of the normal using ``z = sqrt( 1 - dot( xy, xy ) )``. This has two positive benefits:

1. You can make use the ``DXGI_FORMAT_BC5_UNORM`` (i.e. [3Dc](https://wikipedia.org/wiki/3Dc)) for normal map texture compression without any shader or configuration changes.
1. Due to quantization effects, the actual unit length of the normal can drift, so this reconstruction can improve quality by effectively renormalizing the value.

Finally, the green (y) channel is used "as is" in the shader code. Some viewing and materials conventions can require the green channel to be inverted to properly 'push in' or 'push out'. This issue should be handled by modifying the texture content either offline or at load time. _Because the shader reconstructs the z channel, an inverted y channel can result in black pixels on the model if it's backwards._

> In content tools, this setting is usually called "OpenGL" vs. "Direct3D" normal maps. You can also use the [texconv](https://github.com/microsoft/DirectXTex/wiki/Texconv) tool's ``--invert-y`` switch.

# Remarks
This effect implements the classic diffuse [Lambertian](https://wikipedia.org/wiki/Lambertian_reflectance) shading with [Phong](https://wikipedia.org/wiki/Phong_reflection_model) specular highlights lighting model with the addition of per-pixel normals and lighting. Optionally the specular highlights can be implemented as a specular map.

The ``EffectFlags::Texture``, ``EffectFlags::Lighting`` and ``EffectsFlags::PerPixelLighting`` are always enabled for this effect, so use or absence of these flag is ignored for this effect.

The ``EffectFlags::BiasedVertexNormals`` is supported by this effect. This flag should be used if the vertex data contains normals encoded as biased data such as ``DXGI_FORMAT_R10G10B10A2_UNORM``.

For *SkinnedNormalMapEffect*, use of ``EffectFlags::VertexColor`` and ``EffectFlags::Instancing`` will generate a C++ exception.

This effect always performs texturing, so if 'untextured' diffuse rendering is desired you must provide a [1x1 texture](https://github.com/Microsoft/DirectXTK/wiki/media/default.dds) with white (1,1,1,1).

This effect always requires a normal texture, so if 'untextured, smooth' rendering is desired using this effect (i.e. when implementing instancing which is not supported by [[BasicEffect]]), you must provide a [1x1 normal texture](https://github.com/Microsoft/DirectXTK/wiki/media/smoothMap.dds) with (0.5, 0.5, 1, 1).

<table border=0>
 <tr>
  <td>Diffuse map</td>
  <td>Normal map</td>
  <td>Specular map</td>
 </tr>
 <tr>
  <td><img src="https://github.com/Microsoft/DirectXTK/wiki/images/diffusemap.png"></td>
  <td><img src="https://github.com/Microsoft/DirectXTK/wiki/images/normalmap.png"></td>
  <td><img src="https://github.com/Microsoft/DirectXTK/wiki/images/specularmap.png"></td>
 <tr>
</table>

# Further reading
Christian Schüler, "Normal Mapping without Precomputed Tangents", *ShaderX 5*, Chapter 2.6, pp. 131 – 140 and [this blog post](https://www.thetenthplanet.de/archives/1180)

J.M.P. van Waveren and Ignacio Castaño, "Real-Time Normal Map DXT Compression", id Software, February 2008 [PDF](https://developer.download.nvidia.com/whitepapers/2008/real-time-normal-map-dxt-compression.pdf) (note: BC5 is "tangent-space 3Dc")
