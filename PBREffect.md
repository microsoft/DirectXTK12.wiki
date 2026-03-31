|[[DirectXTK]]|[[Effects]]|
|---|---|

**PBREffect** implements a Disney-style (Roughness/Metalness workflow) Physically-Based Renderer ([PBR](https://wikipedia.org/wiki/Physically_based_rendering)) effect using Image-Based Lighting ([IBL](https://wikipedia.org/wiki/Image-based_lighting)) in combination with up to three directional lights. This effect also supports GPU instancing.

**SkinnedPBREffect** extends ``PBREffect`` to support vertex skinning. The skinned effect does not support velocity buffer generation or GPU instancing.

See also [[Effects]], [[PBREffectFactory|EffectFactory]]

**Related tutorials:** [[Physically-based rendering]], [[Multistream rendering and instancing]]

![PBR effect](https://github.com/Microsoft/DirectXTK/wiki/images/pbreffect.png)

```mermaid
classDiagram
class EffectFlags{
    <<enumeration>>
    Texture
    BiasedVertexNormals
    Instancing
    Emissive
    Velocity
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
    +SetLightEnabled()
    +SetLightDirection()
    +SetLightDiffuseColor()
    +EnableDefaultLighting()
}
class PBREffect{
    +SetAlpha()
    +SetConstantAlbedo()
    +SetConstantMetallic()
    +SetConstantRoughness()
    +SetAlbedoTexture()
    +SetNormalTexture()
    +SetRMATexture()
    +SetEmissiveTexture()
    +SetSurfaceTextures()
    +SetIBLTextures()
    +SetRenderTargetSizeInPixels()
}
PBREffect .. EffectFlags
PBREffect --|> IEffect
PBREffect --|> IEffectMatrices
PBREffect --|> IEffectLights
class IEffectSkinning{
    <<Interface>>
    +SetBoneTransforms()
    +ResetBoneTransforms()
}
class SkinnedPBREffect
PBREffect <|-- SkinnedPBREffect
SkinnedPBREffect --|> IEffectSkinning
```

```cpp
class DirectX::PBREffect :
    public DirectX::IEffect,
    public DirectX::IEffectMatrices,
    public DirectX::IEffectLights
```

```cpp
class DirectX::SkinnedPBREffect :
    public DirectX::PBREffect,
    public DirectX::IEffectSkinning
```

# Header
```cpp
#include <Effects.h>
```

# Initialization
Construction requires a Direct3D 12 device, optional effect flags, and [[state description|EffectPipelineStateDescription]]:

```cpp
std::unique_ptr<PBREffect> effect;

RenderTargetState rtState(m_deviceResources->GetBackBufferFormat(),
    m_deviceResources->GetDepthBufferFormat());

EffectPipelineStateDescription pd(
    &InputLayout,
    CommonStates::Opaque,
    CommonStates::DepthDefault,
    CommonStates::CullCounterClockwise,
    rtState);

effect = std::make_unique<PBREffect>(device, EffectFlags::None, pd);
```

```cpp
std::unique_ptr<SkinnedPBREffect> effect;
effect = std::make_unique<SkinnedPBREffect>(device, EffectFlags::None, pd);
```

In addition to the usual effect flags, this effect also supports ``EffectFlags::Emissive`` and ``EffectFlags::Velocity``.

For exception safety, it is recommended you make use of the C++ [RAII](https://wikipedia.org/wiki/Resource_Acquisition_Is_Initialization) pattern and use a ``std::unique_ptr`` or ``std::shared_ptr``

> Older versions of the library used ``, bool emissive = false, bool generateVelocity = false)`` as the final parameters to the ctor. These are replaced with ``EffectFlags`` now.

# Interfaces
PBREffect supports [[IEffect]], [[IEffectMatrices]], and [[IEffectLights]].

SkinnedPBREffect also supports [[IEffectSkinning]].

Fog settings are not supported by these effects.

# Input layout
These effects require ``SV_Position``, ``NORMAL``, and ``TEXCOORD0``.

If instancing is enabled (``EffectFlags::Instancing``), ``PBREffect`` also requires these vertex elements:

```
"InstMatrix",  0, DXGI_FORMAT_R32G32B32A32_FLOAT
"InstMatrix",  1, DXGI_FORMAT_R32G32B32A32_FLOAT
"InstMatrix",  2, DXGI_FORMAT_R32G32B32A32_FLOAT
```

If skinning is used, the vertex layout requires ``BLENDINDICES`` and ``BLENDWEIGHT``.

# Properties

* **SetAlpha**: Sets the alpha (transparency) of the effect. Defaults to 1 (fully opaque). This value is also used for binning opaque vs. transparent geometry.

* **SetConstantAlbedo**, **SetConstantMetallic**, and **SetConstantRoughness**: Used to set the constant value when not using texturing for the albedo, roughness, and metalness information.

* **SetAlbedoTexture**: Sets the albedo texture along with a sampler descriptor with the effect. Can optionally include an alpha channel as well.

* **SetNormalTexture**: Sets the normal texture. Uses the same sampler as the albedo texture.

> See [[NormalMapEffect|NormalMapEffect#normal-maps]] for more details about the normal map texture.

* **SetRMATexture**: Sets the roughness/metalness/ambient-occlusion (RMA) texture. Uses the same sampler as the albedo texture.

> The RMA texture uses the [glTF2](https://github.com/KhronosGroup/glTF) standard order: The _metalness_ is in the B channel, _roughness_ in the G channel, and _ambient occlusion_ in the R channel. If there's no ambient occlusion, then the R channel should be set to all 1.

* **SetEmissiveTexture**: Associates an emissive texture with the effect. Uses the same sampler as the albedo texture. This requires having enabled ``EffectFlags::Emissive`` in the constructor, otherwise it is ignored.

* **SetSurfaceTextures**: Associates a albedo texture, normal texture, and roughness/metalness/ambient-occlusion (RMA) texture along with a sampler descriptor with the effect in one method.

* **SetIBLTextures**: Associates a radiance and irradiance texture along with a sampler descriptor with the effect. The number of miplevels in the radiance texture is also required as this is used to compute roughness.

> The _radiance_ and _irradiance_ map are special cubemaps. They are generated by tools like [AMD Cubemapgen](https://seblagarde.wordpress.com/2012/06/10/amd-cubemapgen-for-physically-based-rendering/), [cmft](https://github.com/dariomanesku/cmft)/[cmftStudio](https://github.com/dariomanesku/cmftStudio), [IBLBaker](https://github.com/derkreature/IBLBaker), and [Lys](https://www.knaldtech.com/lys/).

* **SetRenderTargetSizeInPixels**: Used to set the pixel size of the render target when generating velocity buffers. If ``EffectFlags::Velocity`` is set, then both a Render Target 0 and Render Target 1 must be bound for rendering, and **SetRenderTargetSizeInPixels** should be set for the target pixel size.

# Exceptions

The ctor can throw ``std::bad_alloc`` or ``std::invalid_argument``.

``Apply`` can throw ``std::runtime_error`` for if there's no texture or sampler set.

The methods ``SetLightEnabled``, ``SetLightDirection``, ``SetLightDiffuseColor``, ``SetLightSpecularColor``, and ``SetBoneTransforms`` can throw ``std::invalid_argument``.

The other property methods of this implementation do not throw C++ exceptions.

# Remarks
If ``EffectFlags::Texture`` is not provided, then the effect uses the constant albedo, metallic, and roughness values. Note that use of velocity buffers require texture input.

The ``EffectFlags::Lighting`` and ``EffectsFlags::PerPixelLighting`` are always enabled for these effects, so use or absence of these flag is ignored.

The ``EffectFlags::BiasedVertexNormals`` is supported by these effects. This flag should be used if the vertex data contains normals encoded as biased data such as ``DXGI_FORMAT_R10G10B10A2_UNORM``.

``EffectFlags::Fog`` and ``EffectFlags::VertexColor`` are not supported by these effects.

``PBREffect`` does *not* support both ``EffectFlags::Instancing`` and ``EffectFlags::Velocity`` at the same time.  ``SkinnedPBREffect`` doesn't support either of these effect flags.

<table border=0>
 <tr>
  <td>Albedo (base color) map</td>
  <td>Normal map</td>
  <td>Emissive map</td>
 </tr>
 <tr>
  <td><img src="https://github.com/Microsoft/DirectXTK/wiki/images/pbreffect_albedo.png"></td>
  <td><img src="https://github.com/Microsoft/DirectXTK/wiki/images/pbreffect_normal.png"></td>
  <td><img src="https://github.com/Microsoft/DirectXTK/wiki/images/pbreffect_emissive.png"></td>
 <tr>
</table>

<table border=0>
 <tr>
  <td>Metalness (blue)</td>
  <td>Roughness (green)</td>
  <td>Ambient Occlusion (red)</td>
  <td>Roughness/Metalness/Ambient-Occlusion map</td>
 </tr>
 <tr>
  <td><img src="https://github.com/Microsoft/DirectXTK/wiki/images/pbreffect_metal.png"></td>
  <td><img src="https://github.com/Microsoft/DirectXTK/wiki/images/pbreffect_roughness.png"></td>
  <td><img src="https://github.com/Microsoft/DirectXTK/wiki/images/pbreffect_ao.png"></td>
  <td><img src="https://github.com/Microsoft/DirectXTK/wiki/images/pbreffect_orm.png"></td>
 <tr>
</table>

# Further reading
[Basic Theory of Physically-Based Rendering](https://marmoset.co/posts/basic-theory-of-physically-based-rendering/)

Burley et al. "Physically-Based Shading at Disney", SIGGRAPH 2012 Course: Practical Physically Based Shading in Film and Game Production. [Slides](https://blog.selfshadow.com/publications/s2012-shading-course/burley/s2012_pbs_disney_brdf_slides_v2.pdf)

Karis. "Real Shading in Unreal Engine 4", SIGGRAPH 2013 Course: Physically Based Shading in Theory and Practice. [Slides](https://blog.selfshadow.com/publications/s2013-shading-course/karis/s2013_pbs_epic_slides.pdf) [Notes](https://blog.selfshadow.com/publications/s2013-shading-course/karis/s2013_pbs_epic_notes_v2.pdf)

SIGGRAPH Course: [2012](https://blog.selfshadow.com/publications/s2012-shading-course/) [2013](https://blog.selfshadow.com/publications/s2013-shading-course/) [2014](https://blog.selfshadow.com/2014/08/12/physically-based-shading-at-siggraph-2014/) [2015](https://blog.selfshadow.com/publications/s2015-shading-course/) [2016](https://blog.selfshadow.com/publications/s2016-shading-course/) [2017](https://blog.selfshadow.com/publications/s2017-shading-course/) [2020](https://blog.selfshadow.com/publications/s2020-shading-course/)

Pharr, Jakob, and Humphreys, _Physically Based Rendering: From Theory to Implementation_, Morgan Kaufmann, [website](https://pbrt.org/) [code](https://github.com/mmp/pbrt-v3/)

_The Comprehensive PBR Guide_, Allegorithmic [website](https://www.allegorithmic.com/pbr-guide)

Christian Schüler, "Normal Mapping without Precomputed Tangents", *ShaderX 5*, Chapter 2.6, pp. 131 – 140 and [this blog post](https://www.thetenthplanet.de/archives/1180)

[Art Pipeline for glTF](https://www.khronos.org/blog/art-pipeline-for-gltf)

J.M.P. van Waveren and Ignacio Castaño, "Real-Time Normal Map DXT Compression", id Software, February 2008 [PDF](https://developer.download.nvidia.com/whitepapers/2008/real-time-normal-map-dxt-compression.pdf) (note: BC5 is "tangent-space 3Dc")
