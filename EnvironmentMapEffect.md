This is a native Direct3D 12 implementation of the built-in EnvironmentMapEffect from [XNA Game Studio 4](https://msdn.microsoft.com/en-us/library/microsoft.xna.framework.graphics.environmentmapeffect.aspx) which supports cubic environment mapping.

See also [[Effects]]

# Header
    #include <Effects.h>

# Initialization
Construction requires a Direct3D 12 device.

    std::unique_ptr<EnvironmentMapEffect> effect;
    effect = std::make_unique<EnvironmentMapEffect>(device);

For exception safety, it is recommended you make use of the C++ [RAII](http://en.wikipedia.org/wiki/Resource_Acquisition_Is_Initialization) pattern and use a ``std::unique_ptr`` or ``std::shared_ptr``

# Interfaces

EnvironmentMapEffect supports [[IEffect]], [[IEffectMatrices]], [[IEffectLights]], and [[IEffectFog]]

# Input layout
This effect requires ``SV_Position``, ``NORMAL`` and ``TEXCOORD``.

# Properties

* **SetDiffuseColor**: Sets the diffuse color of the effect. Defaults to white (1,1,1).

* **SetEmissiveColor**: Sets the emissive color of the effect. Defaults to black (0,0,0).

* **SetAlpha**: Sets the alpha (transparency) of the effect. Defaults to 1 (fully opaque).

* **SetTexture**: Associates a texture shader resource view with the effect for the diffuse layer. Can be set to nullptr to remove a reference.

* **SetEnvironmentMap**: Associates the cubemap shader resource view with the effect. Can be set to nullptr to remove a reference.

* **SetEnvironmentMapAmount**: Controls the diffuse vs. environment map blending percentage, and ranges from 0 to 1. It defaults to 1.

* **SetEnvironmentMapSpecular**: Sets the specular color for the environment map if the constructor ```` parameter was set to true. Defaults to black (0,0,0).

* **SetFresnelFactor**: Sets the Frensel factor for the environment map if the constructor ```` parameter was set to to true. Defaults to 1.

# Remarks
EnvironmentMapEffect always uses vertex lighting, and does not support per-pixel lighting (``EffectFlags::PerPixelLighting``) or per-vertex color (``EffectFlags::VertexColor``).

# Further reading

[EnvironmentMapEffect](http://blogs.msdn.com/b/shawnhar/archive/2010/08/09/environmentmapeffect.aspx)  
