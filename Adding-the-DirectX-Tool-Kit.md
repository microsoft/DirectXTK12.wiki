|[[Getting Started]]|
|---|

After creating a new project in [[Using DeviceResources]], the next step is to add the _DirectX Tool Kit_ library and headers to the project so we can make use of it in our code.

# NuGet package manager
The easiest way to achieve this is to use the [NuGet package manager](https://docs.microsoft.com/nuget/what-is-nuget) built into Visual Studio.

* From the drop-down menu, select **Project** / **Manage NuGet Packages...**
* Select "Browse" on the top tab, and make sure the _Package source_ is set to "nuget.org"
* In the text search field type "DirectXTK12" and hit enter to search for the packages
* Select the package with the id **[directxtk12_desktop_2019](https://www.nuget.org/packages/directxtk12_desktop_2019/)** for VS 2019, **[directxtk12_desktop_win10](https://www.nuget.org/packages/directxtk12_desktop_win10/)** for VS 2022, or **[directxtk12_uwp](https://www.nuget.org/packages/directxtk12_uwp/)** for <abbr title="Universal Windows Platform">UWP</abbr>
* Select "Install"
* When finished, close the NuGet Manager

![Manage NuGet Packages](https://github.com/Microsoft/DirectXTK12/wiki/images/nuget.png)

You can check for updates to the NuGet package by selecting "Updates" in the top tab.

> **directxtk12_desktop_2019** supports both VS 2019 and VS 2022 as well since they are [binary compatible](https://docs.microsoft.com/cpp/porting/binary-compat-2015-2017). For **directxtk12_desktop_win10** or **directxtk12_uwp**, use Visual Studio 2022.

# vc Package Manager (VCPKG)
VCPKG supports both MSBuild and CMake integration. VCPKG is included in [Visual Studio 2022](https://devblogs.microsoft.com/cppblog/vcpkg-is-now-included-with-visual-studio/) v17.6 or later. For an example of MSBuild integration using 'manifest mode', see [d3d12game_vcpkg](https://github.com/walbourn/directx-vs-templates/tree/main/d3d12game_vcpkg).

Edit the `vcpkg.json` file to have an entry for the *directxtk12* port:

```
{
  "$schema": "https://raw.githubusercontent.com/microsoft/vcpkg-tool/main/docs/vcpkg.schema.json",
  "dependencies": [
    {
      "name": "directx-dxc",
      "host": true
    },
    "directx-dxc",
    "directx-headers",
    "directx12-agility",
    "directxmath",
    "directxtk12",
    "winpixevent"
  ]
}
```

# Project-to-project references
Another option rather is to use Visual Studio's [project-to-project references](https://devblogs.microsoft.com/cppblog/flexible-project-to-project-references/). This approach is a little more setup, but it does ensure that you are building the full DirectX Tool Kit library as part of your solution, and allows you to make changes directly to the tool kit if desired as well.

* Extract the [release .zip file](https://github.com/Microsoft/DirectXTK12/releases) into a directory relative to the new project you created. For this tutorial, we will assume the ``DirectXTK12`` folder is in the same folder as your new project's Visual Studio Solution (``.sln``) file.
* Right-click on your solution in the Solution Explorer, and select **Add** / **Existing Project...**
* Browse into the "DirectXTK12" folder and select ``DirectXTK_Desktop_20xx_Win10.vcxproj`` for Win32 -or- ``DirectXTK_Windows10_20xx.vcxproj`` for UWP, click "Open"
* If Visual Studio presents a "Security Warning", select "OK". Optional: Uncheck "Ask me for every project in this solution" first.
* Right-click on your project in the Solution Explorer, and select **Add** / **Reference...**
* Check ``DirectXTK12`` and select "OK"
* Click on "Configuration Properties" in the left-hand tree view, then **C/C++** / **General**
* Select "All Configurations" and "All Platforms"
* Edit _Additional Include Directories_ to the relative path to the ``DirectXTK12\Inc`` folder. With our original assumption, you can use ``$(SolutionDir)\DirectXTK12\Inc``.
* Select "OK"

![Add Reference](https://github.com/Microsoft/DirectXTK12/wiki/images/AddReference.png)

![Additional Includes](https://github.com/Microsoft/DirectXTK12/wiki/images/AdditionalIncludes.png)

For more information see [[DirectXTK]] under _Adding to a VS solution_.

> For Xbox One XDK and Microsoft GDK on Xbox apps, you cannot use NuGet as the built library must match the XDK/GDK edition specific headers and shader generation. For *Microsoft GDK for Xbox*, VCPKG and the *directxtk12* port supports [xbox community triplets](https://walbourn.github.io/vcpkg-now-supports-targeting-xbox/).

# CMake projects

## Using directly as a sub-project

For a CMake project, you can copy/clone the DirectXTK12 library into your CMake project repository, and add:

```
add_subdirectory(${CMAKE_SOURCE_DIR}/DirectXTK12 ${CMAKE_BINARY_DIR}/bin/CMake/DirectXTK12)
target_link_libraries(${PROJECT_NAME} PRIVATE DirectXTK12)
```

> If using MinGW/GNUC, you should make use of the vcpkg solution instead. MinGW does not provide a working version of DirectXMath or Direct3D 12 headers, and vcpkg will provide them via the **directxmath** and **directx-headers** ports. Alternatively, you can manually build/install instances directly from GitHub for [DirectXMath](https://github.com/microsoft/DirectXMath) and [DirectX-Headers](https://github.com/microsoft/DirectX-Headers).

## vcpkg C++ Package Manager
For a CMake project, the *DirectX Tool Kit* is available as a CMake package, which you reference from your ``CMakeLists.txt`` as:

```
find_package(directxtk12 CONFIG REQUIRED)

target_link_libraries(${PROJECT_NAME} PRIVATE
    d3d12.lib dxgi.lib dxguid.lib uuid.lib
    kernel32.lib user32.lib
    comdlg32.lib advapi32.lib shell32.lib
    ole32.lib oleaut32.lib
    runtimeobject.lib
    Microsoft::DirectXTK12
)
```

You can build and install the cmake package version using [vcpkg](https://github.com/Microsoft/vcpkg) for the various 'flavors' you require:

```
vcpkg install directxtk12
vcpkg install directxtk12:x64-windows
vcpkg install directxtk12:arm64-uwp
```

If using ``CMakePresets.json`` set the environment variable ``VCPKG_ROOT`` and add:

```
"cacheVariables": {
  CMAKE_TOOLCHAIN_FILE": {
    value": "$env{VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake",
    "type": "FILEPATH"
  }
},
```

If not using **vcpkg**, you have to provide a per-configuration path to the individual installed package in the ``directxtk12_DIR`` variable:

![Setting cmake installed package path](https://github.com/Microsoft/DirectXTK12/wiki/images/cmakepkg.png)

> The `CMakeList.txt` from *directx-vs-templates* for Win32 desktop and UWP C++/WinRT have commented out code to supporting VCPKG integration of *directxtk12*.

# Adding the headers
Now that we have the _DirectX Tool Kit_ usable in your project, the next step is to include the library headers into your project.

General advice for C++ projects is that you should only add the headers you actually use to your project, but to simplify the tutorial we will go ahead and add them all to your new project's **pch.h** header:

```cpp
//
// pch.h
// Header for standard system include files.
//

#pragma once

...

#include "BufferHelpers.h"
#include "CommonStates.h"
#include "DDSTextureLoader.h"
#include "DescriptorHeap.h"
#include "DirectXHelpers.h"
#include "EffectPipelineStateDescription.h"
#include "Effects.h"
#include "GamePad.h"
#include "GeometricPrimitive.h"
#include "GraphicsMemory.h"
#include "Keyboard.h"
#include "Model.h"
#include "Mouse.h"
#include "PostProcess.h"
#include "PrimitiveBatch.h"
#include "RenderTargetState.h"
#include "ResourceUploadBatch.h"
#include "ScreenGrab.h"
#include "SimpleMath.h"
#include "SpriteBatch.h"
#include "SpriteFont.h"
#include "VertexTypes.h"
#include "WICTextureLoader.h"
```

> This does not include the _DirectX Tool Kit for Audio_ header ``Audio.h`` which is covered by another [tutorial](https://github.com/Microsoft/DirectXTK/wiki/Adding-the-DirectX-Tool-Kit-for-Audio).

If using VCPKG, you should prefix all the header names with `directxtk12`:

```cpp
#include <directxtk12/BufferHelpers.h>
#include <directxtk12/CommonStates.h>
#include <directxtk12/DDSTextureLoader.h>
#include <directxtk12/DescriptorHeap.h>
#include <directxtk12/DirectXHelpers.h>
#include <directxtk12/EffectPipelineStateDescription.h>
#include <directxtk12/Effects.h>
#include <directxtk12/GamePad.h>
#include <directxtk12/GeometricPrimitive.h>
#include <directxtk12/GraphicsMemory.h>
#include <directxtk12/Keyboard.h>
#include <directxtk12/Model.h>
#include <directxtk12/Mouse.h>
#include <directxtk12/PostProcess.h>
#include <directxtk12/PrimitiveBatch.h>
#include <directxtk12/RenderTargetState.h>
#include <directxtk12/ResourceUploadBatch.h>
#include <directxtk12/ScreenGrab.h>
#include <directxtk12/SimpleMath.h>
#include <directxtk12/SpriteBatch.h>
#include <directxtk12/SpriteFont.h>
#include <directxtk12/VertexTypes.h>
#include <directxtk12/WICTextureLoader.h>
```

> If using the DLL version of *DirectX Tool Kit*, you may need to add before the include statements ``#define DIRECTX_TOOLKIT_IMPORT`` to resolve link errors. This is normally only needed with MSBuild+VCPKG integration as CMake targets automatically add this define if needed.

Next, adding a C++ namespace using statement to your **Game.cpp** file will make it a bit easier to use the SimpleMath types:

```cpp
//
// Game.cpp -
//

#include "pch.h"
#include "Game.h"

using namespace DirectX;
using namespace DirectX::SimpleMath;

using Microsoft::WRL::ComPtr;

...
```

# Graphics memory

To finish off setup, in the **Game.h** file, add the following variable to the bottom of the Game class's private declarations:

```cpp
std::unique_ptr<DirectX::GraphicsMemory> m_graphicsMemory;
```

In **Game.cpp**, add to the TODO of **CreateDeviceDependentResources**:

```cpp
m_graphicsMemory = std::make_unique<GraphicsMemory>(device);
```

In **Game.cpp**, in **Render** add a call to [[GraphicsMemory]] ``Commit`` right after the present:

```cpp
void Game::Render()
{
    // Don't try to render anything before the first Update.
    if (m_timer.GetFrameCount() == 0)
    {
        return;
    }

    // Prepare the command list to render a new frame.
    m_deviceResources->Prepare();

    auto commandList = m_deviceResources->GetCommandList();

    Clear();

    // TODO: Add your rendering code here.

    // Show the new frame.
    m_deviceResources->Present();
    m_graphicsMemory->Commit(m_deviceResources->GetCommandQueue());
}
```

In **Game.cpp**, add to the TODO of **OnDeviceLost**:

```cpp
m_graphicsMemory.reset();
```

## Technical notes

In DirectX 12, the application must manage the lifetime of all video memory resources. The **GraphicsMemory** class is a helper for managing allocations and lifetimes for an 'upload heap'. This is used for constant buffers, dynamic vertex & index buffers, and as a source for copying data to 'dedicated video memory' on the GPU. Lifetime is managed by 'fences' which are injected once per frame, in combination with reference counts. The **Commit** method must be called once-per-frame to ensure proper tracking and cleanup.

# Shader Model 6

As of the **June 2021** release of *DirectX Tool Kit for DX12*, the library requires Shader Model 6 support. The May 2021 or later version of the [directx-vs-templates]() for DirectX 12 already include the relevant ``CheckFeatureSupport`` to validate this at startup. For more details, see [[Shader Model 6]]. If you see this debug message in your output window running this template, then you should see if your hardware has newer drivers and that you are on Windows 10 (14393) or later:

```
ERROR: Shader Model 6.0 is not supported
```

# Platform notes

If you are using the DirectX Tool Kit with the Xbox One XDK or Microsoft GDK for Xbox, then you may need to build the Xbox shaders that match your release. Generally this is handled automatically, but if you run into problems you can build them directly from the Xbox Developer Command prompt using ``CompileShaders.cmd xbox`` or ``CompileShaders.cmd gxdk`` / ``CompileShaders.cmd gxdk scarlett``.

**Next lessons:** [[Sprites and textures]], [Game controller input](https://github.com/Microsoft/DirectXTK/wiki/Game-controller-input), [Using the SimpleMath library](https://github.com/Microsoft/DirectXTK/wiki/Using-the-SimpleMath-library), [Adding audio to your project](https://github.com/Microsoft/DirectXTK/wiki/Adding-audio-to-your-project)
