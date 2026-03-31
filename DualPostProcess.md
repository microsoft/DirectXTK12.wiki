|[[DirectXTK]]|[[PostProcess]]|
|---|---|

Performs basic post-processing with a built-in set of shaders which operate using two input textures.

```cpp
class DirectX::DualPostProcess : public DirectX::IPostProcess
```

# Header
```cpp
#include "PostProcess.h"
```

# Initialization
Construction requires a Direct3D 12 device, a shader selection parameter, and [[state description|EffectPipelineStateDescription]]:

```cpp
std::unique_ptr<DualPostProcess> postProcess;

RenderTargetState rtState(m_deviceResources->GetBackBufferFormat(),
    m_deviceResources->GetDepthBufferFormat());

postProcess = std::make_unique<DualPostProcess>(device, rtState, DualPostProcess::Merge);
```

For exception safety, it is recommended you make use of the C++ [RAII](https://wikipedia.org/wiki/Resource_Acquisition_Is_Initialization) pattern and use a ``std::unique_ptr`` or ``std::shared_ptr``

# Shader selection

DualPostProcess can be configured to use various pixel shaders when creating the instance:

* **Merge**: Combines two images using provided weights.
* **BloomCombine**: Combines the bloom texture produced by [[BasicPostProcess]] in a final pass with the original scene texture.

# Properties

* ``SetSourceTexture``, ``SetSourceTexture2`` is used to set the input texture as a Shader Resource View Descriptor.

* ``SetMergeParameters`` is used to set the two weights for the _Merge_ shader. Setting these to 0.5,0.5 will blend two images, while setting them both to 1.0 will add the two images together.

* ``SetBloomCombineParameters`` sets the various parameters for the _BloomCombine_ shader as the final pass of implementing a bloom effect.

# Example

A simple use of the *Merge* effect would be to dissolve between two textures (either or both of which could be render textures):

```cpp
ppMerge = std::make_unique<DualPostProcess>(device, rtstate, DualPostProcess::Merge);

// Texture1 is SRV descriptor for the first texture

// Texture2 is SRV descriptor for the second texture

// Both must be in D3D12_RESOURCE_STATE_PIXEL_SHADER_RESOURCE state

ppMerge->SetSourceTexture(m_resourceDescriptors->GetGpuHandle(Descriptors::Texture1));
ppMerge->SetSourceTexture2(m_resourceDescriptors->GetGpuHandle(Descriptors::Texture2));

// Smoothly animate the value t from 0.0 to 1.0 over the time you want the dissolve to take.

ppMerge->SetMergeParameters(t, 1.f - t);
ppMerge->Process(commandList);
```

# Exceptions

Error reporting uses the standard C++ exceptions ``std::exception``, ``std::invalid_argument``, ``std::runtime_error``, or ``std::bad_alloc``.
