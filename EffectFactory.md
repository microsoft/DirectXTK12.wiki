|[[DirectXTK]]|[[Effects]]|
|---|---|

This is a helper object primarily used by the [[Model]] loader implementations to provide sharing of material [[Effects]]. This can be used standalone as well, and allows access to any existing 'materials' definitions already created.

It uses a simple case-sensitive string-based (wide-character) map for finding effect instances that have already been created by the factory, which avoid duplication of resources in complex models and scenes.

# Header
```cpp
#include <Effects.h>
```

```mermaid
classDiagram
class IEffectFactory{
    <<Interface>>
    +CreateEffect()
}
class EffectFactory{
    +SetSharing
    +EnablePerPixelLighting
    +EnableNormalMapEffect
    +EnableFogging
    +EnableInstancing
}
EffectFactory --> IEffectFactory
class NPREffectFactory{
    +SetSharing
    +EnableInstancing
    +SetMode
    +SetDefaultMatCap
    +SetEmissiveAsMatCap
}
NPREffectFactory --> IEffectFactory
class PBREffectFactory{
    +SetSharing
    +EnableInstancing
}
PBREffectFactory --> IEffectFactory
```

```cpp
class DirectX::IEffectFactory
```

```cpp
struct IEffectFactory::EffectInfo
{
    std::wstring        name;
    bool                perVertexColor;
    bool                enableSkinning;
    bool                enableDualTexture;
    bool                enableNormalMaps;
    bool                biasedVertexNormals;
    float               specularPower;
    float               alphaValue;
    XMFLOAT3            ambientColor;
    XMFLOAT3            diffuseColor;
    XMFLOAT3            specularColor;
    XMFLOAT3            emissiveColor;
    int                 diffuseTextureIndex;
    int                 specularTextureIndex;
    int                 normalTextureIndex;
    int                 emissiveTextureIndex;
    int                 samplerIndex;
    int                 samplerIndex2;

    EffectInfo();
}
```

```cpp
class DirectX::EffectFactory : public DirectX::IEffectFactory
```

```cpp
class DirectX::NPREffectFactory : public DirectX::IEffectFactory
```

```cpp
class DirectX::PBREffectFactory : public DirectX::IEffectFactory
```

# Usage

## Initialization
The **EffectFactory**, **NPREffectFactory**, and **PBREffectFactory** constructor requires a Direct3D 12 device, assuming you don't have any textures used in your effects.

```cpp
std::unique_ptr<EffectFactory> fxFactory;
fxFactory = std::make_unique<EffectFactory>( device );
```

-or-

```cpp
std::unique_ptr<NPREffectFactory> fxFactory;
fxFactory = std::make_unique<NPREffectFactory>( device );
```

-or-

```cpp
std::unique_ptr<PBREffectFactory> fxFactory;
fxFactory = std::make_unique<PBREffectFactory>( device );
```

To use textures in your effects, you need to provide your resource heaps typically from [[EffectTextureFactory]]:

```cpp
states = std::make_unique<CommonStates>(device);

fxFactory = std::make_unique<EffectFactory>( device,
    modelResources->Heap(), states->Heap() );
```

For exception safety, it is recommended you make use of the C++ [RAII](https://wikipedia.org/wiki/Resource_Acquisition_Is_Initialization) pattern and use a ``std::unique_ptr`` or ``std::shared_ptr``

## Creating effects

Fill out the ``EffectInfo`` structure, then call **CreateEffect** to obtain an [[Effects]] instance. If the _info.name_ string is provided then any already created effect from the factory that has the same name will be returned as a shared instance rather than a new instance created. If there is a name match, then all the other parameters in the ``EffectInfo`` are ignored.  Otherwise a new effect is created from the provided ``EffectInfo`` parameters.

```cpp
std::shared_ptr<IEffect> CreateEffect(
    const EffectInfo& info,
    const EffectPipelineStateDescription& opaquePipelineState,
    const EffectPipelineStateDescription& alphaPipelineState,
    const D3D12_INPUT_LAYOUT_DESC& inputLayout,
    int textureDescriptorOffset = 0,
    int samplerDescriptorOffset = 0);
```

The _opaquePipelineState_ and _alphaPipelineState_ pipeline states are selected based on the value of ``info.alphaValue`` by comparing to 1.0. These can both point to the same pipeline state description if desired. The ``inputLayout`` of these pipeline state descriptions should be nullptr. See [[EffectPipelineStateDescription]] for more details.

The _textureDescriptorOffset_ and _samplerDescriptorOffset_ values are used as base values when computing the proper descriptor index from ``info.samplerIndex`` and ``info.samplerIndex2``.

The standard factory will create instances of [[BasicEffect]].

* If _info.enableSkinning_ is true, it returns a [[SkinnedEffect]] instance.
* If _info.enableDualTexture_ is true, it returns a [[DualTextureEffect]] instance.
* If _info.enableNormalMaps_ is true, then it returns a [[NormalMapEffect]] instance.
* If _info.enableSkinning_ and _info.enableNormalMaps_ are true, it return a [[SkinnedNormalMapEffect|NormalMapEffect]] instance.

These are kept in distinct 'sharing' lists since they have different input layout requirements.

> ``NormalMapEffect`` or ``SkinnedNormalMapEffect`` are only created if the material defines a normal map texture, _info.enableNormalMaps_ is set, and **EnableNormalMapEffect** is true (the default).

## Creating NPR Effects

The **NPREffectFactory** will create instances of [[NPREffect]]. If _info.enableSkinning_ is true, it creates instances of [[SkinnedNPREffect|NPREffect]]. If _info.enableDualTexture_ is true, it returns a [[DualTextureEffect]] instance.

The rendering mode is set by the factory via the **SetMode** method which defaults to cel shading.

For material capture shading, there is a default material capture texture set by **SetDefaultMatCap** that is used unless the material information includes an emissive texture which is interpreted to be the lit-sphere texture--this behavior can be disabled via ``SetEmissiveAsMatCap(false)``.

> Note that the matcap shares the same sampler slot as any base texture.

## Creating PBR Effects

The **PBREffectFactory** will create instances of [[PBREffect]], and is intended for use with the ``.SDKMESH`` version 2 file variant which defines PBR materials. If _info.enableSkinning_ is true, it creates instances of [[SkinnedPBREffect|PBREffect]].

The albedo (RGB) texture & alpha texture channel is provided in ``info.diffuseTextureIndex``, and the tangent-space normal map is provided in ``info.normalTextureIndex``.

The ``info.specularTextureIndex`` value is used to provide the Occlusion/Roughness/Metalness (ORM) texture for PBR models.

You can also optionally provide an emissive channel texture as ``info.emissiveTextureIndex``.

> Note that the resulting effects still need to have Image-Based-Lighting textures assigned which is typically done as part of rendering.

# Interfaces

The _EffectFactory_, _NPREffectFactory_, and _PBREffectFactory_ are concrete implementations of the _IEffectFactory_ interface, and provides a default implementation and caching policy. This allows the developer to create their own custom version of the Effect Factory by deriving from _IEffectFactory_, which can be used with Model loaders. This could be used for alternative caching policies, substituting special [[Effects]] triggered material name, etc.

# Sharing

You can control the sharing cache with two methods that are implemented for all the built-in effect factories.

This method sets the sharing mode which defaults to true. By setting it to false, **CreateEffect** will always return a new instance rather than returning a cached instance.

```cpp
fxFactory->SetSharing( false );
```

This method clears the sharing cache, which might not release all the instances if they are referenced by other objects.

```cpp
fxFactory->ReleaseCache();
```

# Effects options

Because of the DirectX 12 Pipeline State Object (PSO) model, all effect options must be determined at the time the effect is created.

> These methods are specific to EffectFactory and are not part of the ``IEffectFactory`` interface.

* **EnableInstancing** is used to determine if ``EffectFlags::Instancing`` will be used for the effects that support it.

* **EnableLighting** is used to determine if ``EffectFlags::Lighting`` will be used for BasicEffect instances. This defaults to true.

* **EnablePerPixelLighting** is used to determine if ``EffectFlags::PerPixelLighting`` will be used. This defaults to true.

* **EnableNormalMapEffect** is used to determine if **NormalMapEffect** or **SkinnedNormalMapEffect** is used for models containing normal-map textures. This defaults to true. If set to false, it will use **BasicEffect** or **SkinnedEffect** instead for these materials.

* **EnableFogging** is used to determine if ``EffectFlags::Fog`` will be used. This defaults to false.

# Implementing the interface

This method must be defined by classes that implement this interface:

```cpp
std::shared_ptr<IEffect> __cdecl CreateEffect(
    const EffectInfo& info,
    const EffectPipelineStateDescription& opaquePipelineState,
    const EffectPipelineStateDescription& alphaPipelineState,
    const D3D12_INPUT_LAYOUT_DESC& inputLayout,
    int textureDescriptorOffset = 0,
    int samplerDescriptorOffset = 0) override;
```

> The interface supports move semantics, but not copy semantics.

# Exceptions

Error reporting uses standard C++ exceptions ``std::invalid_argument``, ``std::runtime_error``, ``std::system_error``, and ``std::bad_alloc``.

Most accessor methods are marked `noexcept`, and do not throw C++ exceptions.

# Threading model

Creation of resources is fully asynchronous, so you can create many effects at the same time.
