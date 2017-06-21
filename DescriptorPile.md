The [[DescriptorHeap]] manages heaps of metadata descriptors, but is generally used with static indices (typically in the form of an enumeration). This is useful for many scenarios, but is difficult to use when descriptors usage is data-driven (such as when loading models). To help with this, the DescriptorPile class extends the basic ``DescriptorHeap`` with dynamic index allocation.

# Header

    #include "DescriptorHeap.h"

# Initialization

Creation of a descriptor pile is identical to ``DescriptorHeap``, but typically with a large maximum capability. For example, this is a pile that can have up to 128 descriptors.

    srvPile = std::make_unique<DescriptorPile>(device,
        D3D12_DESCRIPTOR_HEAP_TYPE_CBV_SRV_UAV,
        D3D12_DESCRIPTOR_HEAP_FLAG_SHADER_VISIBLE,
        128);

It's often useful to mix static descriptor indices with dynamically allocated descriptors, so you can provide an optional parameter to reserve part of the range for use with static descriptors:

    enum StaticDescriptors
    {
        Font,
        CtrlFont,
        SceneTex,
        RadianceTex,
        IrradianceTex,
        Reserve
    };

    srvPile = std::make_unique<DescriptorPile>(device,
        D3D12_DESCRIPTOR_HEAP_TYPE_CBV_SRV_UAV,
        D3D12_DESCRIPTOR_HEAP_FLAG_SHADER_VISIBLE,
        128,
        StaticDescriptors::Reserve);

> If more descriptors are reserved or allocated than the capacity, then an exception is thrown.

# Usage

In addition to the methods and properties on a ``DescriptorHeap``, a descriptor pile supports the following methods:

* **Allocate**: Allocates a single descriptor from the pile.

* **AllocateRange**: Allocates 1 or more descriptors from the pile.

# Example

Here is an example of using the descriptor pile with model loading:

    car = Model::CreateFrom*(...);
    ship = Model::CreateFrom*(...);

    modelResources = std::make_unique<EffectTextureFactory>(device,
        resourceUpload, srvPile->Heap());

    states = std::make_unique<CommonStates>(device);

    fxFactory = std::make_unique<EffectFactory>(srvPile->Heap(), states->Heap());

    int txtOffset = 0;
    {
        size_t start, end;
        resourceDescriptors->AllocateRange(car->textureNames.size(), start, end);
        txtOffset = static_cast<int>(start);
    }
    car->LoadTextures(*modelResources, txtOffset);

    carFX = car->CreateEffects(*fxFactory, pdOpaque, pdAlpha, txtOffset);

    {
        size_t start, end;
        m_resourceDescriptors->AllocateRange(ship->textureNames.size(), start, end);
        txtOffset = static_cast<int>(start);
    }
    ship->LoadTextures(*m_modelResources, txtOffset);

    shipFX = car->CreateEffects(*fxFactory, pdOpaque, pdAlpha, txtOffset);

