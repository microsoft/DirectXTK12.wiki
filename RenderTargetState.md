When creating Pipeline State Objects (PSO), DirectX 12 requires knowing the render target format, the depth/stencil buffer format, number of render targets, etc. This information is wrapped up by this helper structure which is used by [[Effects]] and [[SpriteBatch]].

**Related tutorial:** [[Sprites and textures]]

# Header
    #include "RenderTargetState.h"

# Initialization
Typically used during resource creation, with a simple initialization case such as:

    RenderTargetState rtState(m_deviceResources->GetBackBufferFormat(),
        m_deviceResources->GetDepthBufferFormat());
