|[[DirectXTK]]|[[Effects]]|
|---|---|

This is a helper object primarily used by the [[Model]] loader implementations to provide sharing of texture resources. This can be used standalone as well, and allows access to any existing textures definitions already loaded.

It uses a simple case-sensitive string-based (wide-character) map for finding effect instances that have already been created by the factory, which avoid duplication of resources in complex models and scenes.

```mermaid
classDiagram
direction LR
class IEffectTextureFactory{
   <<Interface>>
   +CreateTexture()
}
class EffectTextureFactory
EffectTextureFactory --> IEffectTextureFactory
```

```cpp
class DirectX::IEffectTextureFactory
```

```cpp
class EffectTextureFactory : public IEffectTextureFactory
```

# Header
```cpp
#include <Effects.h>
```

# Usage

## Initialization
The **EffectTextureFactory** constructor requires a Direct3D 12 device, a [[ResourceUploadBatch]], and will create the required resource heap automatically.

```cpp
std::unique_ptr<EffectTextureFactory> modelResources;

ResourceUploadBatch resourceUpload(device);

resourceUpload.Begin();

modelResources = std::make_unique<EffectTextureFactory>( device,
    resourceUploadBatch,
    numberOfDescriptors,
    D3D12_DESCRIPTOR_HEAP_FLAG_NONE);

modelResources->CreateTexture(...);

auto uploadResourcesFinished = resourceUpload.End(m_deviceResources->GetCommandQueue());

// Wait for the upload thread to terminate
uploadResourcesFinished.wait();
```

If you already have created the required heaps, you can provide your own:

```cpp
states = std::make_unique<CommonStates>(device);

resourceDescriptors = std::make_unique<DescriptorHeap>(device,
    Descriptors::Count);

modelResources = std::make_unique<EffectFactory>( device,
    resourceUploadBatch,
    resourceDescriptors->Heap() );
```

For exception safety, it is recommended you make use of the C++ [RAII](https://wikipedia.org/wiki/Resource_Acquisition_Is_Initialization) pattern and use a ``std::unique_ptr`` or ``std::shared_ptr``

## Creating textures
Textures are usually created through the ``LoadTextures`` method of [[Model]], but the factory can also be used directly.

```cpp
modelResources->CreateTexture( L"mytexture.dds", Descriptors::MyTexture );
```

## Rendering

When drawing with texture resources, if you used the first constructor that create it's own heap, you must set it:

```cpp
ID3D12DescriptorHeap* heaps[] = { modelResources->Heap(), states->Heap() };
commandList->SetDescriptorHeaps(static_cast<UINT>(std::size(heaps)), heaps);
```

Otherwise you need to use the usual method of setting a [[DescriptorHeap]]:

```cpp
ID3D12DescriptorHeap* heaps[] = { resourceDescriptors->Heap(), states->Heap() };
commandList->SetDescriptorHeaps(static_cast<UINT>(std::size(heaps)), heaps);
```

> For most built-in [[Effects]] you make use of heap texture samplers, which this code assumes is coming from [[CommonStates]]. If using ``EffectTextureFactory`` with ``SpriteBatch`` and the default static sampler, you could omit setting the states heap.

> To provide flexibility, setting the proper descriptor heaps to render with via ``SetDescriptorHeaps`` is left to the caller. You can create as many heaps as you wish in your application, but remember that you can have only a single texture descriptor heap and a single sampler descriptor heap active at a given time.

# Directories
The **CreateTexture** method assumes the name given is the filename. By default, this is a relative path to the current working directory ([CWD](https://docs.microsoft.com/windows/win32/fileio/changing-the-current-directory)). To cause the factory to look in a specific directory path, use **SetDirectory**.

```cpp
modelResources->SetDirectory( L".\\Assets" );
```

> It will first look in the current working directory for the file, and then look in the specified path given in ``SetDirectory`` if set.

# Interfaces
The _EffectTextureFactory_ is a concrete implementation of the _IEffectTextureFactory_ interface, and provides a default implementation and caching policy. This allows the developer to create their own custom version of the factory by deriving from _IEffectTextureFactory_, which can be used with Model loaders. This could be used for alternative caching policies, locating textures in packed archives, etc.

# Sharing
You can control the sharing cache with two methods that are implemented for _EffectTextureFactory_.

This method sets the sharing mode which defaults to true. By setting it to false, **CreateTexture** will always return a new instance rather than returning a cached instance.

```cpp
modelResources->SetSharing( false );
```

This method clears the sharing cache, which might not release all the instances if they are referenced by other objects.

```cpp
modelResources->ReleaseCache();
```

# Texture options

* **EnableForceSRGB** is used to determine if textures have "force SRGB" set to true for the loaders or not. This defaults to false.

* **EnableAutoGenMips** is used to determine if textures have _generateMipsIfMissing_ / _generateMips_ set to true for the loaders or not. This defaults to false. Keep in mind generating mipmaps at runtime will increase load times.

# Resource access

The method **GetResource** on _EffectTextureFactory_ can be used to obtain the ``ID3D12Resource`` object that's created internally by the texture factory. **GetResourceCount** returns the total number of ``ID3D12Resource`` objects within the factory.

```cpp
size_t slot = modelResources->CreateTexture(...);

ComPtr<ID3D12Resource> res;
bool isCubeMap;
modelResources->GetResource(slot, res.GetAddressOf(), &isCubeMap);
```

# Implementing the interface

This method must be defined by classes that implement this interface:

```cpp
size_t __cdecl CreateTexture(_In_z_ const wchar_t* name,
    int descriptorIndex) override;
```

> The interface supports move semantics, but not copy semantics.

# Exceptions

Error reporting uses standard C++ exceptions ``std::invalid_argument``, ``std::runtime_error``, and ``std::bad_alloc``.

Most properties methods are marked `noexcept`, and do not throw C++ exceptions.

# Threading model
Each EffectTextureFactory requires a [[ResourceUploadBatch]] so it only supports submitting content from one thread at a time. You can load on multiple threads if you create a separate EffectTextureFactory instance per command-list.

[Work Submission in Direct3D 12](https://docs.microsoft.com/windows/win32/direct3d12/command-queues-and-command-lists)
