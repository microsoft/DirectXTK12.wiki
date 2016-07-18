This lesson draws simple shapes in 3D.

# Setup
First create a new project using the instructions from the first two lessons: [[The basic game loop]] and
[[Adding the DirectX Tool Kit]] which we will use for this lesson.

# Background

In the previous lesson, we generated geometry with code using [[PrimitiveBatch]] to draw simple shapes. Here we make use of **GeometricPrimitive** which procedurally generates shapes like spheres, cubes, etc. These 3D shapes are more efficient to render because they make use of indexed primitives, and because they make use of a static rather than dynamic *vertex buffer* and *index buffer*. 

# Drawing a sphere

In the **Game.h** file, add the following variables to the bottom of the Game class's private declarations (right after where you added ``m_graphicsMemory`` as part of the setup):

    DirectX::SimpleMath::Matrix m_world;
    DirectX::SimpleMath::Matrix m_view;
    DirectX::SimpleMath::Matrix m_proj;

    std::unique_ptr<DirectX::GeometricPrimitive> m_shape;

    std::unique_ptr<DirectX::BasicEffect> m_effect;

In **Game.cpp**, add to the TODO of **CreateDevice** after where you have created ``m_graphicsMemory``:

    RenderTargetState rtState(DXGI_FORMAT_B8G8R8A8_UNORM, DXGI_FORMAT_D32_FLOAT);

    EffectPipelineStateDescription pd(
        &GeometricPrimitive::VertexType::InputLayout,
        CommonStates::Opaque,
        CommonStates::DepthDefault,
        CommonStates::CullNone,
        rtState);

    m_effect = std::make_unique<BasicEffect>(m_d3dDevice.Get(), EffectFlags::Lighting, pd);
    m_effect->EnableDefaultLighting();

    m_shape = GeometricPrimitive::CreateSphere();
    
    m_world = Matrix::Identity;

In **Game.cpp**, add to the TODO of **CreateResources**:

    m_view = Matrix::CreateLookAt(Vector3(2.f, 2.f, 2.f),
        Vector3::Zero, Vector3::UnitY);
    m_proj = Matrix::CreatePerspectiveFieldOfView(XM_PI / 4.f,
        float(backBufferWidth) / float(backBufferHeight), 0.1f, 10.f);

In **Game.cpp**, add to the TODO of **OnDeviceLost**:

    m_shape.reset();
    m_effect.reset();

In **Game.cpp**, add to the TODO of **Render**:

    m_effect->SetMatrices(m_world, m_view, m_proj);

    m_effect->Apply(m_commandList.Get());

    m_shape->Draw(m_commandList.Get());

In **Game.cpp**, add to the TODO of **Update**:

    float time = float(timer.GetTotalSeconds());
    
    m_world = Matrix::CreateRotationZ(cosf(time) * 2.f);

Build and run, and you'll see a white lit sphere.

![Screenshot Sphere](https://github.com/Microsoft/DirectXTK/wiki/images/screenshotSphere.PNG)

> _Note:_ Unlike _DirectX Tool Kit for DirectX 11_, you must create your own effect to render with ``GeometricPrimitive``.

# Drawing other built-in shapes

In **Game.cpp** modify the TODO of **CreateDevice**:

    m_shape = GeometricPrimitive::CreateTorus();

Build and run to see a torus instead of a sphere.

![Screenshot Torus](https://github.com/Microsoft/DirectXTK/wiki/images/screenshotTorus.PNG)

You can try out other shapes like a cube, cone, cylinder, dodecahedron, or the classic teapot.

    m_shape = GeometricPrimitive::CreateCube();

    m_shape = GeometricPrimitive::CreateCone();

    m_shape = GeometricPrimitive::CreateCylinder();

    m_shape = GeometricPrimitive::CreateDodecahedron();

    m_shape = GeometricPrimitive::CreateTeapot();

# Adding textures to 3D shapes

Start by saving [earth.bmp](https://github.com/Microsoft/DirectXTK/wiki/images/earth.bmp) into your new project's directory, and then from the top menu select **Project** / **Add Existing Item...**. Select "earth.bmp" and click "OK".

In the **Game.h** file, add the following variable to the bottom of the Game class's private declarations:

    std::unique_ptr<DirectX::DescriptorHeap> m_resourceDescriptors;
    Microsoft::WRL::ComPtr<ID3D12Resource> m_texture;
    std::unique_ptr<DirectX::CommonStates> m_states;

    enum Descriptors
    {
        Earth,
        Count
    };

In **Game.cpp**, add to the TODO of **CreateDevice** (be sure to add it before you create the ``m_effect`` instance, but after you created ``m_graphicsMemory``).

    m_resourceDescriptors = std::make_unique<DescriptorHeap>(m_d3dDevice.Get(),
        D3D12_DESCRIPTOR_HEAP_TYPE_CBV_SRV_UAV,
        D3D12_DESCRIPTOR_HEAP_FLAG_SHADER_VISIBLE,
        Descriptors::Count);

    m_states = std::make_unique<CommonStates>(m_d3dDevice.Get());

    ResourceUploadBatch resourceUpload(m_d3dDevice.Get());

    resourceUpload.Begin();

    DX::ThrowIfFailed(
        CreateWICTextureFromFile(m_d3dDevice.Get(), resourceUpload, L"earth.bmp",
            m_texture.ReleaseAndGetAddressOf(), false));

    CreateShaderResourceView(m_d3dDevice.Get(), m_texture.Get(),
        m_resourceDescriptors->GetCpuHandle(Descriptors::Earth));

    auto uploadResourcesFinished = resourceUpload.End(m_commandQueue.Get());

    WaitForGpu();

    uploadResourcesFinished.wait();

In **Game.cpp**, add to the TODO of **OnDeviceLost**:

    m_texture.Reset();
    m_states.reset();
    m_resourceDescriptors.reset();

In **Game.cpp** modify the TODO of **CreateDevice**:

    m_effect = std::make_unique<BasicEffect>(m_d3dDevice.Get(), EffectFlags::Texture, pd);
    m_effect->EnableDefaultLighting();
    m_effect->SetTexture(m_resourceDescriptors->GetGpuHandle(Descriptors::Earth),
                         m_states->AnisotropicWrap());

    m_shape = GeometricPrimitive::CreateSphere();

In **Game.cpp**, modify to the TODO of **Render**:

    ID3D12DescriptorHeap* heaps[] = { m_resourceDescriptors->Heap(), m_states->Heap() };
    m_commandList->SetDescriptorHeaps(_countof(heaps), heaps);

    m_effect->SetMatrices(m_world, m_view, m_proj);

    m_effect->Apply(m_commandList.Get());

    m_shape->Draw(m_commandList.Get());

In **Game.cpp**, modify to the TODO of **Update**:

    float time = float(timer.GetTotalSeconds());
   
    m_world = Matrix::CreateRotationY(time);

Build and you'll see planet earth spinning.

![Screenshot Earth](https://github.com/Microsoft/DirectXTK/wiki/images/screenshotEarth1.PNG)

# Using custom lighting and effects

By default the geometric primitive renderer uses a simple [[BasicEffect]] with default lighting settings. To get more control over the rendering, you can use your own effect.

In the **Game.h** file, add the following variables to the bottom of the Game class's private declarations:

    std::unique_ptr<DirectX::BasicEffect> m_effect;
    Microsoft::WRL::ComPtr<ID3D11InputLayout> m_inputLayout;

In **Game.cpp** modify the TODO of **CreateDevice**:

    m_effect = std::make_unique<BasicEffect>(m_d3dDevice.Get());
    m_effect->SetTextureEnabled(true);
    m_effect->SetPerPixelLighting(true);
    m_effect->SetLightingEnabled(true);
    m_effect->SetLightEnabled(0, true);
    m_effect->SetLightDiffuseColor(0, Colors::White);
    m_effect->SetLightDirection(0, -Vector3::UnitZ);

    m_shape = GeometricPrimitive::CreateSphere(m_d3dContext.Get());
    m_shape->CreateInputLayout(m_effect.get(),
        m_inputLayout.ReleaseAndGetAddressOf());

    DX::ThrowIfFailed(
       CreateWICTextureFromFile(m_d3dDevice.Get(), L"earth.bmp", nullptr,
            m_texture.ReleaseAndGetAddressOf()));

    m_effect->SetTexture(m_texture.Get());

    m_world = Matrix::Identity;

In **Game.cpp**, add to the TODO of **CreateResources**:

    m_effect->SetView(m_view);
    m_effect->SetProjection(m_proj);

In **Game.cpp**, add to the TODO of **OnDeviceLost**:

    m_effect.reset();
    m_inputLayout.Reset();

In **Game.cpp**, modify to the TODO of **Render**:

    m_effect->SetWorld(m_world);
    m_shape->Draw(m_effect.get(), m_inputLayout.Get());

Build and run to see earth with more 'space-like' lighting.

![Screenshot Earth](https://github.com/Microsoft/DirectXTK/wiki/images/screenshotEarth2.PNG)

**Next lesson:** [[Rendering a model]]

# Further reading

DirectX Tool Kit docs [[Effects]], [[GeometricPrimitive]]