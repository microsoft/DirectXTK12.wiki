This provides a helper for uploading resources such as textures to GPU memory. This class also handles automatic generation of mipmaps using shaders on the GPU.

**Related tutorial:** [[Sprites and textures]]

# Header
    #include "ResourceUploadBatch.h"

# Usage
This helper is typically used during load and setup as follows which ends with a wait to ensure the GPU is ready before rendering is started.

    ResourceUploadBatch resourceUpload(device);

    resourceUpload.Begin();

    DX::ThrowIfFailed(
        CreateDDSTextureFromFile(device, resourceUpload, L"mytexture.dds",
            tex.ReleaseAndGetAddressOf())
    );

    // Upload the resources to the GPU.
    auto uploadResourcesFinished = resourceUpload.End(commandQueue);

    // Wait for the command list to finish executing
    m_deviceResources->WaitForGpu();

    // Wait for the upload thread to terminate
    uploadResourcesFinished.wait();

# Threading model
Each ResourceUploadBatch instance only supports submitting content from one thread at a time, but you can simultaneously submit content on multiple threads if you create a separate ResourceUploadBatch instance per command-list.

[Work Submission in Direct3D 12](https://msdn.microsoft.com/en-us/library/windows/desktop/dn859354.aspx)

# Remarks
Resource uploading is done for 'static' resources where the data is going to reside in GPU memory and be reused. For 'dynamic' data explicit _uploading_ is not needed as the memory is allocated by [[GraphicsMemory]], is both accessible to CPU and GPU, and will be released once the frame is completed.
