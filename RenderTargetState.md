|[[DirectXTK]]|
|---|

When creating Pipeline State Objects (PSO), DirectX 12 requires knowing the render target format, the depth/stencil buffer format, number of render targets, etc. that will be used for rendering. This information is wrapped up by this helper structure which is used by [[Effects]] and [[SpriteBatch]].

**Related tutorial:** [[Sprites and textures]], [[Simple rendering]]

```cpp
class DirectX::RenderTargetState
```

# Header
```cpp
#include "RenderTargetState.h"
```

# Usage

## Initialization
Typically used during resource creation, with a simple initialization case such as the following (assuming your render target's format is ``DXGI_FORMAT_B8G8R8A8_UNORM`` and the depth/stencil buffer is ``DXGI_FORMAT_D32_FLOAT``):

```cpp
RenderTargetState rtState(DXGI_FORMAT_B8G8R8A8_UNORM, DXGI_FORMAT_D32_FLOAT);
```

If using the [[DeviceResources]] abstraction, it should be:

```cpp
RenderTargetState rtState(m_deviceResources->GetBackBufferFormat(),
    m_deviceResources->GetDepthBufferFormat());
```

## MSAA

If you use an multisample anti-aliasing render target, be sure to set the matching sample count:

```cpp
RenderTargetState rtState(msaaBackbufferformat, msaaDepthBufferFormat);
rtState.sampleDesc.Count = 4; // <--- 4x MSAA
```

## MRT

If using multiple render targets, be sure to set the format for each one:

```cpp
RenderTargetState rtState(renderTargetformat, depthBufferFormat);
rtState.numRenderTargets = 3; // <--- doing three render targets at once
// rtState.rtvFormats[0] is set by the ctor above
rtState.rtvFormats[1] = bufferFormatOfSecondRenderTarget;
rtState.rtvFormats[2] = bufferFormatOfThirdRenderTarget;
```

## HDR

When doing High Dynamic Range rendering, you typically use one ``RenderTargetState`` for the HDR render target, and then another for the UI that is drawn after tone-mapping.

```cpp
RenderTargetState hdrState(m_hdrScene->GetFormat(), m_deviceResources->GetDepthBufferFormat());

// Use hdrState for 3D HDR scene objects (Model, Effects, etc.)

RenderTargetState rtState(m_deviceResources->GetBackBufferFormat(), DXGI_FORMAT_UNKNOWN);

// Use rtState for UI-related objects (SpriteBatch, ToneMapPostProcess, etc.)
```

## SwapChain

There are ctors that take ``DXGI_SWAP_CHAIN_DESC`` or ``DXGI_SWAP_CHAIN_DESC1`` for the render target format and MSAA sample settings.

# Fields

* **sampleMask** is the sample mask for the render target. See [D3D12_GRAPHICS_PIPELINE_STATE_DESC.SampleMask](https://learn.microsoft.com/windows/win32/api/d3d12/ns-d3d12-d3d12_graphics_pipeline_state_desc). It defaults to having all bits set.

* **numRenderTargets** is the number of simultaneous render targets.

* **rtvFormats** is an array of render target formats.

* **dsvFormat** is the depth/stencil format or `DXGI_FORMAT_UNKNOWN`.

* **sampleDesc** is the MSAA sample description for the render target.

* **nodeMask** is the node mask for the render target for [[Multi-GPU]] usage. See [D3D12_GRAPHICS_PIPELINE_STATE_DESC.NodeMask](https://learn.microsoft.com/windows/win32/api/d3d12/ns-d3d12-d3d12_graphics_pipeline_state_desc). It defaults to 0.

# Exceptions

This class does not throw C++ exceptions, and is marked `noexcept`.
