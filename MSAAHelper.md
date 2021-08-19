This provides a helper class for managing multisampling render target/depth-stencil buffers.

[MSAAHelper.h](https://github.com/Microsoft/DirectXTK12/wiki/MSAAHelper.h)

```cpp
```

[MSAAHelper.cpp](https://github.com/Microsoft/DirectXTK12/wiki/MSAAHelper.cpp)

```cpp
```

# Example

In your **Game.h** header file, add:

```cpp
#include "MSAAHelper.h"
```

And then add a variable declaration to the private section of your **Game** class:

```cpp
std::unique_ptr<DX::MSAAHelper> m_msaaHelper;
```

For MSAA rendering, you typically use a MSAA depth/stencil buffer. Therefore, you should create the [[DeviceResources]] instance without a depth buffer (which is non-MSAA) by passing ``DXGI_FORMAT_UNKNOWN`` for the depth-buffer format. In the **Game** constructor modify:

```cpp
// Depth-buffer managed by MSAAHelper.
m_deviceResources = std::make_unique<DX::DeviceResources>(
    DXGI_FORMAT_B8G8R8A8_UNORM,
    DXGI_FORMAT_UNKNOWN);
m_deviceResources->RegisterDeviceNotify(this);
```

Then add (where ``MSAA_COUNT`` is your target sample count)

```
m_msaaHelper = std::make_unique<DX::MSAAHelper>(
    m_deviceResources->GetBackBufferFormat(),
    DXGI_FORMAT_D32_FLOAT,
    MSAA_COUNT);

m_msaaHelper->SetClearColor(Colors::CornflowerBlue);
```

In the **CreateDeviceDependentResources** method, add:

```cpp
// Set the MSAA device. Note this updates GetSampleCount.
m_msaaHelper->SetDevice(device);
```

In the **CreateWindowSizeDependentResources** method, call:

```cpp
auto size = m_deviceResources->GetOutputSize();

// Set window size for MSAA.
m_msaaHelper->SetWindow(size);
```

Make sure to update your render target state when creating any PSO objects for rendering as MSAA:

```cpp
RenderTargetState rtState(m_deviceResources->GetBackBufferFormat(),
    m_msaaHelper->GetDepthBufferFormat());
rtState.sampleDesc.Count = m_msaaHelper->GetSampleCount();
```

Since you are rendering to the MSAA render target & depth/stencil buffer rather than to the standard DeviceResources instances, update your **Clear** method as follows:

```cpp
// Clear the views.
...

auto rtvDescriptor = m_msaaHelper->GetMSAARenderTargetView();
auto dsvDescriptor = m_msaaHelper->GetMSAADepthStencilView();
```

The **Render** function should work as written, but the Prepare and Present calls will need updated:

```cpp
// Prepare the command list to render a new frame.
m_deviceResources->Prepare();
auto commandList = m_deviceResources->GetCommandList();
m_msaaHelper->Prepare(commandList);

...
// Show the new frame.
m_msaaHelper->Resolve(commandList, m_deviceResources->GetRenderTarget());
m_deviceResources->Present(D3D12_RESOURCE_STATE_PRESENT);
m_graphicsMemory->Commit(m_deviceResources->GetCommandQueue());
```

Be sure to add to your **OnDeviceLost**:

```cpp
// Release MSAA resources.
m_msaaHelper->ReleaseDevice();
```

# Remarks

This helper class uses the 'default' quality for simplicity.

If the requested sample count isn't supported, it will use the largest value that is supported. For example, if you request 8, but the device only supports 4 it will use 4x. If no MSAA sample count is valid for the given formats, it will throw a C++ exception.

You can provide the before state for the backbuffer resource to both Prepare and Resolve as an optional parameter, as well as the after state for the backbuffer buffer when calling Resolve.  Combined with the state parameters on DeviceResources Prepare and Present, you can optimize various MSAA and post-processing state transitions as needed.
