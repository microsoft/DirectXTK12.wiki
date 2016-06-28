In order to render with resources like textures, DirectX 12 requires a descriptor to provide the meta-data required. This helper provides a simple manager for the GPU memory heap of resource descriptors.

# Header
    #include "DescriptorHeap.h"

# Initialization

The client application maintains a list of identifiers for each resource, such as:

    enum Descriptors
    {
        WindowsLogo,
        Count = 256
    };

    resourceDescriptors = std::make_unique<DescriptorHeap>(device,
        D3D12_DESCRIPTOR_HEAP_TYPE_CBV_SRV_UAV,
        D3D12_DESCRIPTOR_HEAP_FLAG_SHADER_VISIBLE,
        Descriptors::Count);

You can then use this to create shader resource view as a resource descriptor:

    D3D12_SHADER_RESOURCE_VIEW_DESC desc = {};
    ...
    device->CreateShaderResourceView(tex, &desc,
        resourceDescriptors->GetCpuHandle(Descriptors::WindowsLogo)); 

# Usage
To render, the descriptor heap must be made active on the current command list:

    ID3D12DescriptorHeap* heaps[] = { resourceDescriptors->Heap() };
    commandList->SetDescriptorHeaps(1, heaps);

References to elements on the heap are made using the client identifiers:

    sprites->Begin(commandList);
    sprites->Draw(m_resourceDescriptors->GetGpuHandle(Descriptors::WindowsLogo),
        GetTextureSize(m_windowsLogo.Get()),
        XMFLOAT2(10, 75), nullptr, Colors::White);
    sprites->End();
