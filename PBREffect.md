This effect implements a Disney-style (Roughness/Metalness workflow) Physically-Based Renderer ([PBR](https://en.wikipedia.org/wiki/Physically_based_rendering)) effect using Image-Based Lighting ([IBL](https://en.wikipedia.org/wiki/Image-based_lighting)) in combination with up to three directional lights.

See also [[Effects]]

# Header
    #include <Effects.h>

# Initialization
Construction requires a Direct3D 12 device, optional effect flags, and [[state description|EffectPipelineStateDescription]]:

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

For exception safety, it is recommended you make use of the C++ [RAII](http://en.wikipedia.org/wiki/Resource_Acquisition_Is_Initialization) pattern and use a ``std::unique_ptr`` or ``std::shared_ptr``

The constructor takes two additional optional parameters that control use of an emissive map and generation of a velocity buffer. If _emissive_ is set to true, then **SetEmissiveTexture** must be used, otherwise it is ignored. If _generateVelocity_ is set to true, then both a Render Target 0 and Render Target 1 must be bound for rendering, and **SetRenderTargetSizeInPixels** should be set for the target pixel size.

    PBREffect(ID3D12Device* device, int effectFlags,
        const EffectPipelineStateDescription& pipelineDescription,
        bool emissive = false, bool generateVelocity = false);

# Interfaces
PBREffect supports [[IEffect]], [[IEffectMatrices]], and [[IEffectLights]].

# Input layout
This effect requires ``SV_Position``, ``NORMAL``, ``TEXCOORD0``, and ``TANGENT``.

# Properties

* **SetAlpha**: Sets the alpha (transparency) of the effect. Defaults to 1 (fully opaque).

* **SetConstantAlbedo**, **SetConstantMetallic**, and **SetConstantRoughness**: Used to set the constant value when not using texturing for the roughness/metalness/ambient-occlusion information.

* **SetSurfaceTextures**: Associates a albedo texture, normal texture, and roughness/metalness/ambient-occlusion (RMA) texture along with a sampler descriptor with the effect.

> The RMA texture uses the [glTF2](https://github.com/KhronosGroup/glTF) standard order: The _metalness_ is in the B channel, _roughness_ in the G channel, and _ambient occlusion_ in the R channel. If there's no ambient occlusion, then the R channel should be set to all 1.

* **SetIBLTextures**: Associates a radiance and irradiance texture along with a sampler descriptor with the effect. The number of miplevels in the radiance texture is also required as this is used to compute roughness.

> The _radiance_ and _irradiance_ map are special cubemaps.

* **SetEmissiveTexture**: Associates an emissive texture with the effect. Uses the same sampler as **SetSurfaceTextures**.

* **SetRenderTargetSizeInPixels**: Used to set the pixel size of the render target when generating velocity buffers.

# Remarks
If ``EffectFlags::Texture`` is not provided, then the effect uses the constant albedo, metallic, and roughness values. Note that use of velocity buffers require texture input.

The ``EffectFlags::Lighting`` and ``EffectsFlags::PerPixelLighting`` are always enabled for this effect, so use or absence of these flag is ignored for this effect.

The ``EffectFlags::BiasedVertexNormals`` is supported by this effect. This flag should be used if the vertex data contains normals and tangents encoded as biased data such as ``DXGI_FORMAT_R10G10B10A2_UNORM``.

``EffectFlags::Fog`` and ``EffectFlags::VertexColor`` are not supported by this effect.

# Further reading
[Basic Theory of Physically-Based Rendering](https://www.marmoset.co/toolbag/learn/pbr-theory)

[SIGGRAPH 2016 Course](http://blog.selfshadow.com/publications/s2016-shading-course/)

Pharr, Jakob, and Humphreys, _Physically Based Rendering: From Theory to Implementation_, Morgan Kaufmann, [website](http://pbrt.org/) [code](https://github.com/mmp/pbrt-v3/)

_The Comprehensive PBR Guide_, Allegorithmic [website](https://www.allegorithmic.com/pbr-guide)
