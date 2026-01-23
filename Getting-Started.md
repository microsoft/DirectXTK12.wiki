This is the _Getting Started_ tutorial for _DirectX Tool Kit_ which introduces the reader to using the DirectX Tool Kit with DirectX 12 in C++. This takes the form of a series of tutorial lessons for introducing the various functional parts of the tool kit. If you are just looking for basic integration instructions, see [[Adding to a VS solution|DirectXTK#adding-to-a-vs-solution]].

> If you are new to DirectX, the place to start is the _DirectX Tool Kit for DirectX 11_ [tutorials](https://github.com/Microsoft/DirectXTK/wiki/Getting-Started). DirectX 12 is an expert API which builds on knowing the ins & outs of DirectX 11. DirectX 12 is an extremely low-level API designed for graphic experts who have a solid understanding of the architecture of modern GPU hardware. Both DirectX 11 and DirectX 12 provide access to the same core hardware features on Windows 10 / Windows 11, but drive the hardware in different ways which can allow a well-optimized DirectX 12 engine to achieve much lower CPU overhead than in DirectX 11.

> That said, if you already know the DirectX 11 version of DirectX Tool Kit, you'll find the DirectX 12 version familiar and will have an easier time with the transition.

> DirectX 12 is also required to take advantage of Shader Model 6, DirectX Raytracing, Amplification & Mesh Shaders, or other [DirectX 12 Ultimate](https://devblogs.microsoft.com/directx/announcing-directx-12-ultimate/) hardware features.

# Background
This tutorial assumes the reader is familiar with the basics of C++ programming using Microsoft Visual C++, including writing code, building applications, and basic debugging. Coding conventions here will make use of C++11 language features such as ``nullptr``, ``auto``, ranged-based ``for`` loops, simple _lambdas_  (aka anonymous functions), the standard smart-pointer ``std::unique_ptr`` / ``std::make_unique<T>()``, and ``std::function<>``.There is also one class that requires basic use of ``std::future``. Familiarity with the Standard C++ Library ``std::wstring`` and the ``std::vector`` container are required as well.

* [Welcome back to C++ - Modern C++](https://docs.microsoft.com/cpp/cpp/welcome-back-to-cpp-modern-cpp)
* [C++ Language and Standard Libraries](https://docs.microsoft.com/cpp/cpp/c-cpp-language-and-standard-libraries)
* [Tools for Visual C++ Development](https://docs.microsoft.com/cpp/ide/ide-and-tools-for-visual-cpp-development)
* [Smart Pointers](https://docs.microsoft.com/cpp/cpp/smart-pointers-modern-cpp)
* [ComPtr](https://github.com/Microsoft/DirectXTK/wiki/ComPtr)

> If you are more comfortable with C#, then you should consider [SharpDX](https://github.com/sharpdx/SharpDX/) and [read this blog post](https://devblogs.microsoft.com/dotnet/choose-a-net-game-engine/).

The tutorial assumes the reader is already familiar with the DirectX 12 API, and is an expert in graphics programming. If you are already an expert in Direct3D 11 but are new to the DirectX 12 API, then you should start by reviewing the _Direct3D 12 Programming Guide_ on [Microsoft Docs](https://docs.microsoft.com/windows/win32/direct3d12/directx-12-programming-guide).

* [Getting Started with Direct3D 12](https://walbourn.github.io/getting-started-with-direct3d-12/)
* [Porting from Direct3D 11 to Direct3D 12](https://docs.microsoft.com/windows/win32/direct3d12/porting-from-direct3d-11-to-direct3d-12)
* [DirectX 12: DirectX 11 to DirectX 12 porting guide](https://www.youtube.com/watch?v=BV64mdOCgZo) (YouTube video)

> Note that Direct3D 12 and _DirectX Tool Kit_ are not Windows Runtime (aka "WinRT") components, so we do not make use of the C++/CX language extensions (a.k.a. ``/ZW`` switch) or C++/WinRT language projections, although it is compatible with both of those programming models. _DirectX Tool Kit_ is a 'pure' C++ library, which is why it's not directly usable by Visual Basic, C# or HTML+JavaScript applications.

# Error handling
One thing that many C++ developers, particularly game developers, may not be all that familiar with is "C++ Exception Handling". This is distinct from "Structured Exception Handling" (SEH) which some developers have seen in the past, and can leave an unfavorable impression of C++ EH. On both ARM and x64 native platforms, C++ EH is very efficient, although the x86 32-bit implementation does have some quirks. In any case, _DirectX Tool Kit_ uses C++ Exception Handling for most error conditions, just as the Standard Template Library (STL) does and the standard behavior of the operator ``new``.

* [Errors and Exception Handling](https://docs.microsoft.com/cpp/cpp/errors-and-exception-handling-modern-cpp)
* [C++ Exception Handling](https://docs.microsoft.com/cpp/cpp/cpp-exception-handling)
* [Exception Handling (Debugging)](https://docs.microsoft.com/visualstudio/debugger/managing-exceptions-with-the-debugger)
* [ThrowIfFailed](https://github.com/Microsoft/DirectXTK/wiki/ThrowIfFailed)

For debugging exceptions thrown by the _DirectX Tool Kit_, you should enable the checkbox next to ``std::exception`` in the Visual Studio Exception Settings dialog (_Debug_ -> _Windows_ -> _Exception Settings_). It's not on by default. Then select the "C++ Exceptions" line, right-click and select the <kbd>+</kbd> button, and type ``DirectX::com_exception`` to add that one. If working with the [Direct3D VS Game templates](https://github.com/walbourn/directx-vs-templates) you should do this once more typing ``DX::com_exception``.

![Exception Settings](https://github.com/Microsoft/DirectXTK/wiki/images/DebugExcept.PNG)

> For some more detail on how the Visual Studio debugger deals with exceptions, read [this](https://devblogs.microsoft.com/devops/understanding-exceptions-while-debugging-with-visual-studio/) blog post.

# Audience
These tutorials are written with game development in mind as the target application since games are an excellent fit for the 'immersive DirectX app' model. DirectX 12 can also be used for non-game applications. The reader is assumed to be familiar with Direct3D programming and have a basic understanding of the DirectX 12 API.

# System requirements
The DirectX Tool Kit for DirectX 12 tutorials assume you are using Windows 10 or Windows 11. You also need a graphics card with DirectX 12 capable drivers. The *DirectX Tool Kit* only requires the ``D3D_FEATURE_LEVEL_11_0`` Direct3D hardware feature level with Shader Model 6 support.

While a version of DirectX 12 is available for [Windows 7 SP1](https://devblogs.microsoft.com/directx/porting-directx-12-games-to-windows-7/) along with a [down-level XAudio 2.9](https://aka.ms/XAudio2Redist), this is not a good development environment for DirectX 12 applications. Tools like [PIX](https://devblogs.microsoft.com/pix/), the debug layer, etc. are only available on Windows 10 / Windows 11, which you should use for development even if planning to utilize the Windows 7 support.

For more information on Windows 7 support, see [GitHub](https://microsoft.github.io/DirectX-Specs/d3d/D3D12onWin7.html). *Note that there is no support for DirectX 12 on Windows 8.x*.

# Software setup
For learning purposes, these instructions are going to focus on the following setup:

* Visual Studio 2019 (16.11) or Visual Studio 2022 Community, Professional, Premium, or Ultimate
* Windows 10 SDK ([19041](https://walbourn.github.io/windows-10-may-2020-update-sdk/) is the minimum supported version)
* Windows 10 (May 2020 Update a.k.a. Version 2004 is recommended) or Windows 11

We will be using a Win32 desktop application project template, but all these techniques and APIs apply to Universal Windows Platform (UWP) apps and Xbox as well.

> There is no need to install the legacy DirectX SDK to use _DirectX Tool Kit_. The DirectX SDK is [deprecated](https://docs.microsoft.com/windows/win32/directx-sdk--august-2009-), and has no DirectX 12 material. Since the DirectX Tool Kit for DirectX 12 projects are built with ``_WIN32_WINNT`` set to ``0x0A00``, _DirectX Tool Kit for Audio_ will make use of XAudio 2.9 which is included with Windows 10 / Windows 11 and the Windows SDK. There is also no need to use the ``DXSDK_DIR`` environment variable. This was only used by the legacy DirectX SDK and by an early DirectX 12 SDK Beta. The DirectX 12 headers & libraries are part of the standard Windows SDK.

## Visual Studio 2019 / 2022
When using the [new lightweight installer](https://devblogs.microsoft.com/cppblog/the-lightweight-visual-studio-15-installer/) be sure to select the appropriate workloads. Here are the recommended options to select:

* Workload: _Game development with C++_ or _Desktop development with C++_

For UWP apps, include:

* Workload: _Universal Windows Platform development_
* Optional component: _C++ Universal Windows Platform tools_

# Utility Header

The ``D3DX12.H`` utility header is not part of the Windows SDK, nor is it a part of the *DirectX Tool Kit*. It's commonly used in DirectX 12 C++ programming, and is included as part of a number of templates including the [Direct3D Game Visual Studio templates](https://github.com/walbourn/directx-vs-templates/wiki) used for this tutorial. It's not actually required for DirectX 12 development, but it does contain useful helper code.

You can obtain the latest version of this utility header from [GitHub](https://github.com/microsoft/DirectX-Headers/blob/main/include/directx/d3dx12.h). See the [wiki](https://github.com/Microsoft/DirectXTK12/wiki/DirectXHelpers#direct3d-12-core-helpers) for more details.

When using the *DirectX 12 Agility SDK* NuGet package or the **directx-headers** VCPKG port, the latest version of `D3DX12.H` is included in those packages.

> Note that for Xbox development, ``D3DX12_X.H`` and ``D3DX12_XS.H`` are in the Xbox One XDK / Microsoft GDKX.

# Samples

For a quick introduction to DirectX 12 programming, take a look at the [Introductory Graphics](https://github.com/Microsoft/Xbox-ATG-Samples#introductory-graphics) samples on [Xbox-ATG-Samples](https://github.com/Microsoft/Xbox-ATG-Samples). For the *Microsoft GDK*, these samples are available on [Xbox-GDK-Samples](https://github.com/microsoft/Xbox-GDK-Samples#intrographics).

* Basic drawing: *SimpleTriangle12*
* Basic texturing: *SimpleTexture12*
* Basic lighting: *SimpleLighting12*
* DirectCompute: *SimpleCompute12*
* Tessellation: *SimpleBezier12*
* Instancing: *SimpleInstancing12*
* Multisample Antialiasing: *SimpleMSAA12*

The official samples for DirectX 12 are available on [GitHub](https://github.com/Microsoft/DirectX-Graphics-Samples/).

# Tutorials

* [[The basic game loop]]
* [[Using DeviceResources]]
* [[Adding the DirectX Tool Kit]]

## Graphics

* [[Sprites and textures]]
* [[Drawing text]]
* [[Simple rendering]]
* [[Line drawing and anti-aliasing]]
* [[3D shapes]]
* [[Rendering a model]]
* [[Animating using model bones]]
* [[Using skinned models]]
* [[Using advanced shaders]]
* [[Multistream rendering and instancing]]
* [[Writing custom shaders]]
* [[Authoring an Effect]]
* [[Using HDR rendering]]
* [[Physically-based rendering]]

## Input, Math, Audio
For materials on using DirectX Tool Kit's Input, Math, and Audio support, see the *DirectX Tool Kit for DirectX 11* [tutorials](https://github.com/Microsoft/DirectXTK/wiki/Getting-Started#input) as all those types and classes are identical.

# Resources

[Dual-use Coding Techniques for Games](https://aka.ms/Fo3su4)

[C++ Core Guidelines](https://github.com/isocpp/CppCoreGuidelines)

# Further reading

Luna, *Introduction to 3D Game Programming with DirectX 12*, Mercury Learning & Information (March 24, 2016)

Meyers, *Effective Modern C++: 42 Specific Ways to Improve Your Use of C++11 and C++14*, O'Reilly Media (November 2014)

Varcholik, *Real-Time 3D Rendering with DirectX and HLSL: A Practical Guide to Graphics Programming*, Addison-Wesley (May 31, 2014)
