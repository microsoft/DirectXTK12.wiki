This effect extends [[BasicEffect]] to support normal-mapping and an optional specular map. It supports texture mapping, vertex coloring, directional per-pixel lighting, and fog.

See also [[Effects]]

# Header
    #include <Effects.h>

# Initialization
Construction requires a Direct3D 12 device, optional effect flags, and state description:

    std::unique_ptr<AlphaTestEffect> effect;

    RenderTargetState rtState(m_deviceResources->GetBackBufferFormat(),
        m_deviceResources->GetDepthBufferFormat());

    EffectPipelineStateDescription pd(
        &InputLayout,
        CommonStates::Opaque,
        CommonStates::DepthDefault,
        CommonStates::CullCounterClockwise,
        rtState);

    effect = std::make_unique<AlphaTestEffect>(device, EffectFlags::None, pd);

Construction requires a Direct3D 11 device.

    std::unique_ptr<NormalMapEffect> effect;
    effect = std::make_unique<NormalMapEffect>(device);

For exception safety, it is recommended you make use of the C++ [RAII](http://en.wikipedia.org/wiki/Resource_Acquisition_Is_Initialization) pattern and use a ``std::unique_ptr`` or ``std::shared_ptr``

The constructor takes one additional optional parameter that controls use of a specular map. If set to true, then **SetSpecularTexture** must be used, otherwise it is ignored.

    NormalMapEffect(ID3D12Device* device, int effectFlags,
        const EffectPipelineStateDescription& pipelineDescription,
        bool specularMap = true);

# Interfaces

NormalMapEffect supports [[IEffect]], [[IEffectMatrices]], and [[IEffectLights]], and [[IEffectFog]]. ``EffectFlags::Fog`` is required to enable fogging.

# Input layout
This effect requires ``SV_Position``, ``NORMAL``, ``TEXCOORD0``, and ``TANGENT``. If per-vertex colors are enabled (``EffectFlags::VertexColor``)., it also requires ``COLOR``.

# Properties

* **SetDiffuseColor**: Sets the diffuse color of the effect. Defaults to white (1,1,1). Alpha channel (.w component) is ignored.

* **SetEmissiveColor**: Sets the emissive color of the effect. Defaults to black (0,0,0).

* **SetSpecularColor**: Sets the specular color of the effect. Defaults to white (1,1,1).

* **SetSpecularPower**: Sets the specular power of the effect. Defaults to 16. _Settings power to 0 can cause strange rendering artifacts._

* **DisableSpecular**: Disables the specular lighting for the effect. Sets the color to black (0,0,0) and power to 1.

* **SetAlpha**: Sets the alpha (transparency) of the effect. Defaults to 1 (fully opaque).

* **SetColorAndAlpha**: Sets the diffuse color of the effect and the alpha (transparency).

* **SetTexture**: Associates a diffuse/albeto texture and sampler descriptor with the effect.

* **SetNormalTexture**: Associates a normal map texture for the effect. Uses the same sampler as **SetTexture**.

* **SetSpecularTexture**: Associates a specular texture with the effectUses the same sampler as **SetTexture**.

# Remarks

This effect always performs per-pixel lighting. Calls to ``SetLightingEnabled(false);`` will generate a C++ exception, and calls to **SetPerPixelLighting** are ignored.

The ``EffectFlags::Texture``, ``EffectFlags::Lighting`` and ``EffectsFlags::PerPixelLighting`` are always enabled for this effect, so use or absence of these flag is ignored for this effect.

This effect always performs texturing, so if 'untextured' diffuse rendering is desired you must provide a 1x1 texture with white (1,1,1,1).