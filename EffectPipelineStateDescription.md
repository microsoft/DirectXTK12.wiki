When creating Pipeline State Objects (PSO), DirectX 12 requires the input layout, blend state, depth/stencil state, rasterizer state, and primitive topology along with the [[RenderTargetState]] that will be used for rendering. This information is wrapped up by this helper structure which is used by [[Effects]] or can be used directly providing your own shaders.

**Related tutorial:** [[Simple rendering]], [[3D shapes]]

# Header
```cpp
#include "EffectPipelineStateDescription.h"
```

# Initialization

Typically used during resource creation such as the following, typically used with values from [[CommonStates]]:

```cpp
RenderTargetState rtState(m_deviceResources->GetBackBufferFormat(),
    m_deviceResources->GetDepthBufferFormat());

EffectPipelineStateDescription pd(
    &InputLayout,
    CommonStates::Opaque,
    CommonStates::DepthDefault,
    CommonStates::CullCounterClockwise,
    rtState);
```

# Usage

The full parameter list is as follows:

```cpp
EffectPipelineStateDescription(
    const D3D12_INPUT_LAYOUT_DESC* inputLayout,
    const D3D12_BLEND_DESC& blend,
    const D3D12_DEPTH_STENCIL_DESC& depthStencil,
    const D3D12_RASTERIZER_DESC& rasterizer,
    const RenderTargetState& renderTarget,
    D3D12_PRIMITIVE_TOPOLOGY_TYPE primitiveTopology
        = D3D12_PRIMITIVE_TOPOLOGY_TYPE_TRIANGLE,
    D3D12_INDEX_BUFFER_STRIP_CUT_VALUE stripCutValue
        = D3D12_INDEX_BUFFER_STRIP_CUT_VALUE_DISABLED)
```

You can set _inputLayout_ to nullptr when the input layout comes from another source (see [[EffectFactory]] and [[Model]]) or if there's no vertex buffer being bound for rendering.

# Creating Pipeline State Objects

While generally used by [[Effects]] internally, you can use this public method to create your own PSO based on the state description:

```cpp
ComPtr<ID3D12PipelineState> pso;

// You provide the required root signature for your shaders
ID3D12RootSignature* rootSignature = ...;

D3D12_SHADER_BYTECODE vertexShader = { ... };
D3D12_SHADER_BYTECODE pixelShader= { ... };

pd.CreatePipelineState(
    device,
    rootSignature,
    vertexShader,
    pixelShader,
    &pso);
```

The helper method only supports providing the Vertex Shader and Pixel Shader stages as these are the most common ones used by the tool kit. If you need to use other stages like the Geometry Shader, Hull Shader, etc. then use can use ``ID3D12Device::CreateGraphicsPipelineState`` directly and the ``GetDesc`` method to get the basic parameters from the class.

```cpp
ComPtr<ID3D12PipelineState> pso;

D3D12_GRAPHICS_PIPELINE_STATE_DESC psoDesc = pd.GetDesc();
psoDesc.pRootSignature = rootSignature;
// psoDesc.VS = { ... };
// psoDesc.PS = { ... };
// psoDesc.DS = { ... };
// psoDesc.HS = { ... };
// psoDesc.GS = { ... };
// psoDesc.StreamOutput = { ... };
DX::ThrowIfFailed(
    device->CreateGraphicsPipelineState(&psoDesc, IID_GRAPHICS_PPV_ARGS(&pso));
```

# Hash Function

Since the pipeline state description is a large structure, the [[EffectFactory]] relies on a hashing function to see if two descriptions are the same.

```cpp
uint32_t hash = pd.ComputeHash();
```

> This hash is a simple CRC32, and is not cryptographically secure.

*Note that the hash currently ignores the input layout.*

# Threading model
Creation of resources is fully asynchronous, so you can create many PSOs at the same time.

# Further reading
[Managing Graphics Pipeline State in Direct3D 12](https://docs.microsoft.com/en-us/windows/desktop/direct3d12/managing-graphics-pipeline-state-in-direct3d-12)

[Root Signatures](https://docs.microsoft.com/en-us/windows/desktop/direct3d12/root-signatures)
