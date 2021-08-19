In this lesson we learn about other built-in shader types and some of their uses.

# Setup
First create a new project using the instructions from the first two lessons: [[The basic game loop]] and
[[Adding the DirectX Tool Kit]] which we will use for this lesson.

# Environment mapping

Environment mapping (also known as [reflection mapping](https://en.wikipedia.org/wiki/Reflection_mapping)) is a common technique for adding reflections of the surrounding environment to 3D rendered materials using a [cubemap](https://en.wikipedia.org/wiki/Cube_mapping).

Start by saving [wood.dds](https://github.com/Microsoft/DirectXTK/wiki/media/wood.dds) and [cubemap.dds](https://github.com/Microsoft/DirectXTK/wiki/media/cubemap.dds) into your new project's directory, and then from the top menu select **Project / Add Existing Item....** Select "wood.dds" and click "OK". Repeat for "cubemap.dds"

In the **Game.h** file, add the following variables to the bottom of the Game class's private declarations (right after the ``m_graphicsMemory`` variable you already added as part of setup):

```cpp
DirectX::SimpleMath::Matrix m_world;
DirectX::SimpleMath::Matrix m_view;
DirectX::SimpleMath::Matrix m_proj;
std::unique_ptr<DirectX::CommonStates> m_states;
std::unique_ptr<DirectX::GeometricPrimitive> m_shape;
std::unique_ptr<DirectX::EnvironmentMapEffect> m_effect;
std::unique_ptr<DirectX::DescriptorHeap> m_resourceDescriptors;
Microsoft::WRL::ComPtr<ID3D12Resource> m_texture;
Microsoft::WRL::ComPtr<ID3D12Resource> m_cubemap;

enum Descriptors
{
    Wood,
    EnvMap,
    Count
};
```

In **Game.cpp**, add to the TODO of **CreateDevice** after where you have created ``m_graphicsMemory``:

```cpp
RenderTargetState rtState(DXGI_FORMAT_B8G8R8A8_UNORM, DXGI_FORMAT_D32_FLOAT);

m_resourceDescriptors = std::make_unique<DescriptorHeap>(m_d3dDevice.Get(),
    Descriptors::Count);

ResourceUploadBatch resourceUpload(m_d3dDevice.Get());

resourceUpload.Begin();

DX::ThrowIfFailed(
    CreateDDSTextureFromFile(m_d3dDevice.Get(), resourceUpload, L"wood.dds",
        m_texture.ReleaseAndGetAddressOf(), false));

CreateShaderResourceView(m_d3dDevice.Get(), m_texture.Get(),
    m_resourceDescriptors->GetCpuHandle(Descriptors::Wood));

bool isCubeMap = false;
DX::ThrowIfFailed(
    CreateDDSTextureFromFile(m_d3dDevice.Get(), resourceUpload, L"cubemap.dds",
        m_cubemap.ReleaseAndGetAddressOf(), false, 0, nullptr, &isCubeMap));

CreateShaderResourceView(m_d3dDevice.Get(), m_cubemap.Get(),
    m_resourceDescriptors->GetCpuHandle(Descriptors::EnvMap), isCubeMap);

m_states = std::make_unique<CommonStates>(m_d3dDevice.Get());

EffectPipelineStateDescription pd(
    &GeometricPrimitive::VertexType::InputLayout,
    CommonStates::Opaque,
    CommonStates::DepthDefault,
    CommonStates::CullNone,
    rtState);

m_effect = std::make_unique<EnvironmentMapEffect>(m_d3dDevice.Get(),
    EffectFlags::Lighting | EffectFlags::Fresnel, pd);
m_effect->EnableDefaultLighting();

m_effect->SetTexture(m_resourceDescriptors->GetGpuHandle(Descriptors::Wood),
    m_states->LinearWrap());
m_effect->SetEnvironmentMap(m_resourceDescriptors->GetGpuHandle(Descriptors::EnvMap),
    m_states->LinearWrap());

m_shape = GeometricPrimitive::CreateTeapot();

m_world = Matrix::Identity;

auto uploadResourcesFinished = resourceUpload.End(m_commandQueue.Get());

uploadResourcesFinished.wait();
```

In **Game.cpp**, add to the TODO of **CreateResources**:

```cpp
m_view = Matrix::CreateLookAt(Vector3(2.f, 2.f, 2.f),
    Vector3::Zero, Vector3::UnitY);
m_proj = Matrix::CreatePerspectiveFieldOfView(XM_PI / 4.f,
    float(backBufferWidth) / float(backBufferHeight), 0.1f, 10.f);

m_effect->SetView(m_view);
m_effect->SetProjection(m_proj);
```

In **Game.cpp**, add to the TODO of **OnDeviceLost**:

```cpp
m_states.reset();
m_shape.reset();
m_effect.reset();
m_texture.Reset();
m_cubemap.Reset();
m_resourceDescriptors.reset();
```

In **Game.cpp**, add to the TODO of **Render**:

```cpp
ID3D12DescriptorHeap* heaps[] = { m_resourceDescriptors->Heap(), m_states->Heap() };
m_commandList->SetDescriptorHeaps(static_cast<UINT>(std::size(heaps)), heaps);

m_effect->SetWorld(m_world);
m_effect->Apply(m_commandList.Get());

m_shape->Draw(m_commandList.Get());
```

In **Game.cpp**, add to the TODO of **Update**:

```cpp
float time = float(timer.GetTotalSeconds());

m_world = Matrix::CreateRotationZ(cosf(time) * 2.f);
```

Build and run to see the teapot rendered with a 'glossy' material.

![Screenshot of teapot](https://github.com/Microsoft/DirectXTK/wiki/images/screenshotTeapot.PNG)

In **Game.cpp** add the following to the TODO section of **Update**:

```cpp
m_effect->SetFresnelFactor(cosf(time * 2.f));
```

Build and run to see the effect of animating the Fresnel factor.

![Screenshot of teapot](https://github.com/Microsoft/DirectXTK/wiki/images/screenshotTeapot2.PNG)

## Technical Notes

> In versions of the tookit before August 2020, the creation of the environment map effect would be ``m_effect = std::make_unique<EnvironmentMapEffect>(m_d3dDevice.Get(), EffectFlags::Lighting, pd);`` or ``m_effect = std::make_unique<EnvironmentMapEffect>(m_d3dDevice.Get(), EffectFlags::Lighting, pd, true);``. In current versions, the defaulted bool parameters have been replaced with ``EffectFlags::Fresnel`` and ``EffectFlags::Specular``.

# Normal mapping

[[NormalMapEffect]] is similar to the [[BasicEffect]] with the addition of a [normal texture map](https://en.wikipedia.org/wiki/Normal_mapping) and an optional [specular texture map](https://en.wikipedia.org/wiki/Specularity).

Starting with the project from the exercise above, download [normalMap.dds](https://github.com/Microsoft/DirectXTK/wiki/media/normalMap.dds) into your project's directory, and then from the top menu select **Project / Add Existing Item....** Select "normalMap.dds" and click "OK".

In the **Game.h** file, add the following variables to the bottom of the Game class's private declarations:

```cpp
Microsoft::WRL::ComPtr<ID3D12Resource> m_normalTexture;
```

Modify the Descriptors enum:

```cpp
enum Descriptors : size_t
{
    Wood,
    EnvMap,
    NormalMap,
    Count
};
```

Also change the definition of **m_effect**:

```cpp
std::unique_ptr<DirectX::NormalMapEffect> m_effect;
```

In **Game.cpp**, add to the TODO of **CreateDevice** with the other texture loading:

```cpp
DX::ThrowIfFailed(
    CreateDDSTextureFromFile(device, resourceUpload, L"normalMap.dds",
        m_normalTexture.ReleaseAndGetAddressOf(), false));

CreateShaderResourceView(device, m_normalTexture.Get(),
    m_resourceDescriptors->GetCpuHandle(Descriptors::NormalMap));
```

And change the creation of the effect:

```cpp
m_effect = std::make_unique<NormalMapEffect>(m_d3dDevice.Get(), EffectFlags::None, pd);

m_effect->SetNormalTexture(m_resourceDescriptors->GetGpuHandle(Descriptors::NormalMap));
```

You'll also need to comment out the calls to **SetEnvironmentMap** and **SetFresnelFactor**.

In **Game.cpp**, add to the TODO of **OnDeviceLost**:

```cpp
m_normalTexture.Reset();
```

Build and run to see the normal mapped effect rendering a bumpy teapot:

![Screenshot of teapot](https://github.com/Microsoft/DirectXTK/wiki/images/screenshotTeapot3.PNG)

# Hemisphere lighting

[[DebugEffect]] is intended primarily to visualize normals/tangents, but it also supports hemispherical ambient lighting. This basic form of lighting is useful for seeing 3D shapes, as well as providing a gradient color for skydomes, etc.

Once again, we start with the project from the previous exercises.

In the **Game.h** file, change the definition of **m_effect**:

```cpp
std::unique_ptr<DirectX::DebugEffect> m_effect;
```

In **Game.cpp**, change the creation of the effect:

```cpp
m_effect = std::make_unique<DebugEffect>(m_d3dDevice.Get());

m_effect->SetHemisphericalAmbientColor(Colors::DarkBlue, Colors::Purple);
```

You'll also need to comment out the calls to **EnableDefaultLighting**, **SetTexture**, **SetNormalTexture**, **SetEnvironmentMap** and **SetFresnelFactor**.

Build and run to see the debug effect rendering a blue/purple gradient teapot:

![Screenshot of teapot](https://github.com/Microsoft/DirectXTK/wiki/images/screenshotTeapot4.PNG)

# More to explore

* The [[EnvironmentMapEffect]] also supports spherical environment maps (a [DirectX 9](https://docs.microsoft.com/en-us/windows/win32/direct3d9/spherical-environment-mapping) feature) and dual-parabolic environment maps.

* [[PBREffect]] is a Disney-style [Physically-Based Rendering](https://en.wikipedia.org/wiki/Physically_based_rendering) effect which uses albedo maps, normal map, and roughness/metalness/ambient-occlusion map along with two cubemaps for [Image-Based Lighting](https://en.wikipedia.org/wiki/Image-based_lighting).

* [[DualTextureEffect]] is used to render a material with two textures applied. This requires the input layout to contain a second set of _texture coordinates_. This does not perform vertex or per-pixel lighting, as the second texture is most often a [lightmap](https://en.wikipedia.org/wiki/Lightmap) with statically computed lighting information.  ``.SDKMESH`` and the [Content Exporter](https://aka.ms/dxsdkcontentexporter) support exporting light-mapped models which utilize this effect (see ``-lightmaps``).

* The [[AlphaTestEffect]] is used to perform pixel rejection based on an alpha reference value and function selection. It's primarily to implement techniques that relied on legacy Direct3D 9 alpha testing render state. This effect is independent of the depth/stencil tests set in ``D3D12_DEPTH_STENCIL_DESC.DepthFunc`` and ``StencilFunc``.

**Next lessons:** [[Using HDR rendering]]

# Further reading

DirectX Tool Kit docs [[Effects]], [[EffectPipelineStateDescription]], [[RenderTargetState]]
