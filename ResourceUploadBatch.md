This provides a helper for uploading resources such as textures to GPU memory.

# Header
    #include "ResourceUploadBatch.h"

# Usage
This helper is typically used during load and setup as follows:

    ResourceUploadBatch resourceUpload(device);

    resourceUpload.Begin();

    DX::ThrowIfFailed(
        CreateDDSTextureFromFile(device, &resourceUpload, L"assets\\windowslogo.dds", m_texture2.ReleaseAndGetAddressOf())
    );

    // Upload the resources to the GPU.
    auto uploadResourcesFinished = resourceUpload.End(m_deviceResources->GetCommandQueue());

    // Wait for the command list to finish executing
    m_deviceResources->WaitForGpu();

    // WaitForGpu also implies our resource upload will have finished, so wait for the upload thread to terminate
    uploadResourcesFinished.wait();
