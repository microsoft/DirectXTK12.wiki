|[[Getting Started]]|
|---|

This lesson loads and draws models in 3D.

# Setup
First create a new project using the instructions from the earlier lessons: [[Using DeviceResources]] and
[[Adding the DirectX Tool Kit]] which we will use for this lesson.

# Creating a model
Source assets for models are often stored in Autodesk FBX, Wavefront OBJ, or similar formats. A build process is used to convert them to a more run-time friendly format that is easier to load and render.

For this tutorial, we will make of use of the [DirectXMesh](https://go.microsoft.com/fwlink/?LinkID=324981) **meshconvert** command-line tool.  Start by saving [cup._obj](https://github.com/Microsoft/DirectXTK/wiki/media/cup._obj), [cup.mtl](https://github.com/Microsoft/DirectXTK/wiki/media/cup.mtl), and [cup.jpg](https://github.com/Microsoft/DirectXTK/wiki/images/cup.jpg) into your new project's directory, and then from the top menu select **Project** / **Add Existing Item...**. Select "cup.jpg" and click "OK".

1. Download the [Meshconvert.exe](https://github.com/microsoft/DirectXMesh/releases/latest/download/meshconvert.exe) from the _DirectXMesh_ site save the EXE into your project's folder.
1. Open a Command Prompt and then change to your project's folder.

Run the following command-line

```
meshconvert cup._obj -sdkmesh -nodds -y --flip-u
```

Then from the top menu in Visual Studio select **Project** / **Add Existing Item...**. Select [cup.sdkmesh](https://github.com/Microsoft/DirectXTK12/wiki/cup.sdkmesh) and click "OK".

> If you are using a Universal Windows Platform app or Xbox project rather than a Windows desktop app, you need to manually edit the Visual Studio project properties on the ``cup.sdkmesh`` file and make sure "Content" is set to "Yes" so the data file will be included in your packaged build.

## Technical notes
* The switch ``-sdkmesh`` selects the output type. The **meshconvert** command-line tool also supports ``-sdkmesh2``, ``-cmo``, and ``-vbo``. See [Geometry formats](https://directxmesh.codeplex.com/wikipage?title=Geometry%20formats) for more information.
* The switch ``-nodds`` causes any texture file name references in the material information of the source file to stay in their original file format (such as ``.png`` or ``.jpg``). Otherwise, it assumes you will be converting all the needed texture files to a ``.dds`` instead.
* The ``--flip-u`` flips the direction of the texture coordinates. Since [SimpleMath](https://github.com/Microsoft/DirectXTK/wiki/SimpleMath) and these tutorials assume we are using _right-handed viewing coordinates_ and the model was created using _left-handed viewing coordinates_ we have to flip them to get the text in the texture to appear correctly.
* The switch `-y` indicates that it is ok to overwrite the output file in case you run it multiple times.

> _DirectX Tool Kit for DirectX 12_ does not support ``.cmo`` models.

# Drawing a model

In the **Game.h** file, add the following variables to the bottom of the Game class's private declarations (right after where you added ``m_graphicsMemory`` as part of setup):

```cpp
DirectX::SimpleMath::Matrix m_world;
DirectX::SimpleMath::Matrix m_view;
DirectX::SimpleMath::Matrix m_proj;

std::unique_ptr<DirectX::CommonStates> m_states;
std::unique_ptr<DirectX::EffectFactory> m_fxFactory;
std::unique_ptr<DirectX::EffectTextureFactory> m_modelResources;
std::unique_ptr<DirectX::Model> m_model;
DirectX::Model::EffectCollection m_modelNormal;
```

> In *DirectX Tool Kit*, a ``Collection`` type is an alias for a ``std::vector<>``. In this case, it's a vector of shared-pointers to ``IEffect`` interface instances (i.e. ``std::vector<std::shared_ptr<IEffect>>``).

In **Game.cpp**, add to the TODO of **CreateDeviceDependentResources** right after you create ``m_graphicsMemory``:

```cpp
m_states = std::make_unique<CommonStates>(device);

m_model = Model::CreateFromSDKMESH(device, L"cup.sdkmesh");

ResourceUploadBatch resourceUpload(device);

resourceUpload.Begin();

m_modelResources = m_model->LoadTextures(device, resourceUpload);

m_fxFactory = std::make_unique<EffectFactory>(m_modelResources->Heap(), m_states->Heap());

auto uploadResourcesFinished = resourceUpload.End(
    m_deviceResources->GetCommandQueue());

uploadResourcesFinished.wait();

RenderTargetState rtState(m_deviceResources->GetBackBufferFormat(),
    m_deviceResources->GetDepthBufferFormat());

EffectPipelineStateDescription pd(
    nullptr,
    CommonStates::Opaque,
    CommonStates::DepthDefault,
    CommonStates::CullClockwise,
    rtState);

m_modelNormal = m_model->CreateEffects(*m_fxFactory, pd, pd);

m_world = Matrix::Identity;
```

> Our model doesn't use alpha-blending which is why we have used ``pd`` twice in the call to ``CreateEffects``. See below for more details.

In **Game.cpp**, add to the TODO of **CreateWindowSizeDependentResources**:

```cpp
auto size = m_deviceResources->GetOutputSize();

m_view = Matrix::CreateLookAt(Vector3(2.f, 2.f, 2.f),
    Vector3::Zero, Vector3::UnitY);
m_proj = Matrix::CreatePerspectiveFieldOfView(XM_PI / 4.f,
    float(size.right) / float(size.bottom), 0.1f, 10.f);
```

In **Game.cpp**, add to the TODO of **OnDeviceLost** where you added ``m_graphicsMemory.reset()``:

```cpp
m_states.reset();
m_fxFactory.reset();
m_modelResources.reset();
m_model.reset();
m_modelNormal.clear();
```

In **Game.cpp**, add to the TODO of **Render**:

```cpp
ID3D12DescriptorHeap* heaps[] = { m_modelResources->Heap(), m_states->Heap() };
commandList->SetDescriptorHeaps(static_cast<UINT>(std::size(heaps)), heaps);

Model::UpdateEffectMatrices(m_modelNormal, m_world, m_view, m_proj);

m_model->Draw(commandList, m_modelNormal.cbegin());
```

In **Game.cpp**, add to the TODO of **Update**:

```cpp
auto time = static_cast<float>(timer.GetTotalSeconds());

m_world = Matrix::CreateRotationZ(cosf(time) * 2.f);
```

Build and run and you will see our cup model rendered with default lighting:

![Screenshot of cup model](https://github.com/Microsoft/DirectXTK/wiki/images/screenshotCup.PNG)

<details><summary><i>Click here for troubleshooting advice</i></summary>
<p>If you get a runtime exception, then you may have the "cup.jpg" or "cup.sdkmesh" in the wrong folder, have modified the "Working Directory" in the "Debugging" configuration settings, or otherwise changed the expected paths at runtime of the application. You should set a break-point on <code>Model::CreateFromSDKMESH</code> and step into the code to find the exact problem.</p></details>

> The render function must set descriptor heaps using ``SetDescriptorHeaps``. This allows the application to use their own heaps instead of the ``EffectTextureFactory`` class for where the textures are in memory. You can freely mix and match heaps in the application, but remember that you can have only a single texture descriptor heap and a single sampler descriptor heap active at any given time.

# Optimizing vertex & index buffers

By default, the Model loaders create the vertex and index buffers using ``GraphicsMemory`` which is "upload heap" memory. You can render directly from this, but it has the same performance as the 'dynamic' VBs/IBs. We can improve rendering performance by transferring the VBs/IBs to dedicated video memory with a call to **LoadStaticBuffers**.

In **Game.cpp** modify the TODO of **CreateDeviceDependentResources**:

```cpp
...
m_model = Model::CreateFromSDKMESH(device, L"cup.sdkmesh");

ResourceUploadBatch resourceUpload(device);

resourceUpload.Begin();

m_model->LoadStaticBuffers(device, resourceUpload);

m_modelResources = m_model->LoadTextures(device, resourceUpload);
...
```

# Rendering with alpha-blending

To support rendering with proper blending, the Model class maintains two lists of ' parts' for each mesh in the model. One list contains all the opaque parts which use the first ``EffectPipelineDescription`` instance and are drawn first. The other list contains all the parts that require alpha-blending.

The model we are using does not have alpha-blended materials, so we can use the same ``EffectPipelineDescription`` twice above. The more general pattern is to provide one description with opaque settings and one with alpha settings. Assuming we are using non-premultipled alpha for your alpha-blended textures, you'd use:

```cpp
EffectPipelineStateDescription pdAlpha(
    nullptr,
    CommonStates::NonPremultiplied,
    CommonStates::DepthDefault,
    CommonStates::CullClockwise,
    rtState);

m_modelNormal = m_model->CreateEffects(*m_fxFactory, pd, pdAlpha);
```

# Rendering with different states

In *DirectX Tool Kit for DX12* materials/effects are kept as a distinct phase of loading from the geometry. This is because in DirectX 12, the Pipeline State Objects (PSOs) capture not only the shaders but also all rendering state including the render target format and configuration. That means in practice you will need multiple sets of effects instances for a single model even if you are using the same shaders over again.

In the **Game.h** file, add the following variable to the bottom of the Game class's private declarations:

```cpp
DirectX::Model::EffectCollection m_modelWireframe;
```

In **Game.cpp**, add to the TODO of **CreateDeviceDependentResources** after you create the ``m_modelNormal`` effect array:

```cpp
EffectPipelineStateDescription pdWire(
    nullptr,
    CommonStates::Opaque,
    CommonStates::DepthDefault,
    CommonStates::Wireframe,
    rtState);

m_modelWireframe = m_model->CreateEffects(*m_fxFactory, pdWire, pdWire);
```

In **Game.cpp**, add to the TODO of **OnDeviceLost**:

```cpp
m_modelWireframe.clear();
```

In **Game.cpp**, modify the TODO of **Render**:

```cpp
ID3D12DescriptorHeap* heaps[] = { m_modelResources->Heap(), m_states->Heap() };
commandList->SetDescriptorHeaps(static_cast<UINT>(std::size(heaps)), heaps);

Model::UpdateEffectMatrices(m_modelWireframe, m_world, m_view, m_proj);

m_model->Draw(commandList, m_modelWireframe.cbegin());
```

Build and run and you will see our cup model rendered with default lighting in wireframe mode:

![Screenshot of fogged cup model](https://github.com/Microsoft/DirectXTK/wiki/images/screenshotCupWireframe.PNG)

# Updating effects settings in a model

The Model class **CreateEffects** method creates effects for the loaded materials which are set to default lighting parameters. Because the effects system is flexible, we must first enable [C++ Run-Time Type Information](https://docs.microsoft.com/cpp/cpp/run-time-type-information) (RTTI) in order to safely discover the various interfaces supported at runtime. From the drop-down menu, select **Project** / **Properties**. Set to "All Configurations" / "All Platforms". On the left-hand tree view select **``C/C++``** / **Language**. Then set "Enable Run-Time Type Information" to "Yes". Click "OK".

![Screenshot C++ RTTI settings](https://github.com/Microsoft/DirectXTK12/wiki/images/settingsRTTI.PNG)

In the **Game.h** file, add the following variable to the bottom of the Game class's private declarations:

```cpp
DirectX::Model::EffectCollection m_modelFog;
```

In **Game.cpp**, add to the TODO of **CreateDeviceDependentResources** after you create the ``m_modelNormal`` / ``m_modelWireframe`` effect arrays:

```cpp
m_fxFactory->EnableFogging(true);
m_fxFactory->EnablePerPixelLighting(true);
m_modelFog = m_model->CreateEffects(*m_fxFactory, pd, pd);

for (auto& effect : m_modelFog)
{
    auto lights = dynamic_cast<IEffectLights*>(effect.get());
    if (lights)
    {
        lights->SetLightEnabled(0, true);
        lights->SetLightDiffuseColor(0, Colors::Gold);
        lights->SetLightEnabled(1, false);
        lights->SetLightEnabled(2, false);
    }

    auto fog = dynamic_cast<IEffectFog*>(effect.get());
    if (fog)
    {
        fog->SetFogColor(Colors::CornflowerBlue);
        fog->SetFogStart(3.f);
        fog->SetFogEnd(4.f);
    }
}
```

In **Game.cpp**, add to the TODO of **OnDeviceLost**:

```cpp
m_modelFog.clear();
```

In **Game.cpp**, modify the TODO of **Render**:

```cpp
ID3D12DescriptorHeap* heaps[] = { m_modelResources->Heap(), m_states->Heap() };
commandList->SetDescriptorHeaps(static_cast<UINT>(std::size(heaps)), heaps);

Model::UpdateEffectMatrices(m_modelFog, m_world, m_view, m_proj);

m_model->Draw(commandList, m_modelFog.cbegin());
```

Build and run to get our cup with a colored light, per-pixel rather than vertex lighting, and fogging enabled.

![Screenshot of fogged cup model](https://github.com/Microsoft/DirectXTK/wiki/images/screenshotCupFog.PNG)

## Technical notes
Here we've made use to two C++ concepts:
* The ``dynamic_cast`` operator allows us to safely determine if an effect in the model supports [[lighting|IEffectLights]] and/or [[fog|IEffectFog]] using the C++ run-time type checking. If the [[IEffect]] instance does not support the desired interface, the cast returns a nullptr and our code will skip those settings.
* We used a [ranged-based for loop](https://en.cppreference.com/w/cpp/language/range-for) to run through the fog effects array.

In _DirectX Tool Kit for DirectX 11_ the effect would select the proper shaders to use when you called ``Apply``. With the Direct3D 12 _Pipeline State Object_, the shader configuration must be chosen when the effect is created. Therefore, we used ``EnableFogging`` and ``EnablePerPixelLighting`` on the effect factory to ensure the effects for ``m_modelFog`` were created with ``EffectFlags::PerPixelLighting |  EffectFlags::Fog``.

In _DirectX Tool Kit for DirectX 11_, the model loading is all done in single function and is then ready to render. Because of the design of DirectX 12, model loading is actually done in distinct phases:

1. Load the geometry into upload buffers, and load the texture/material information into system memory (``CreateFromSDKMESH``, ``CreateFromVBO``).
1. Upload the geometry into video memory. This is optional, but is recommended for performance (``LoadStaticBuffers``) .
1. Load required textures for the material information and upload them to video memory based on the texture information from step 1 (``LoadTextures``).
1. Create one or more arrays of effect instances to generate the required PSOs based on the material information from step 1 (``CreateEffects``).

This design also allows you to just use Model for the geometry and then render using our own materials/textures systems.

# More to explore

* The Model class can also be used with a Physically-Based Rendering (PBR) pipeline via [[PBREffectFactory|EffectFactory]]. See [[Physically-based rendering]] for more information.

* The Model class can also be used with a Non-Photorealistic Rendering (NPR) pipeline via [[NPREffectFactory|EffectFactory]].

**Next lesson:** [[Animating using model bones]]

# Further reading

DirectX Tool Kit docs [[EffectFactory]], [[EffectTextureFactory]], [[Effects]], [[EffectPipelineStateDescription]], [[Model]], [[RenderTargetState]]
