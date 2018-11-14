This is the _Getting Started_ tutorial for _DirectX Tool Kit_ which introduces the reader to using the DirectX Tool Kit with DirectX 12.

> If you are new to DirectX, the place to start is the _DirectX Tool Kit for DirectX 11_ [tutorials](https://github.com/Microsoft/DirectXTK/wiki/Getting-Started). DirectX 12 is an expert API which builds on knowing the ins & outs of DirectX 11. DirectX 12 is an extremely low-level API designed for graphic experts who have a solid understanding of the architecture of modern GPU hardware, and can essentially write the DirectX 11 Runtime from scratch. Both DirectX 11 and DirectX 12 provide access to the same hardware features on Windows 10, but drive the hardware in different ways which can allow a well-optimized DirectX 12 engine to achieve much lower CPU overhead than in DirectX 11.

# Background
This tutorial assumes the reader is familiar with the basics of C++ programming using Microsoft Visual C++, including writing code, building applications, and basic debugging. Coding conventions here will make use of C++11 language features such as ``nullptr``, ``auto``, simple _lambdas_  (aka anonymous functions), and the standard smart-pointer ``std::unique_ptr`` / ``std::make_unique<T>()``, but will generally be otherwise 'core' C++. Some aspects of the library make use of perfect-forwarding and variadic templates in the implementation, but the client code doesn't need to use these features directly.

* [C++ Language and Standard Libraries](https://docs.microsoft.com/en-us/cpp/cpp/c-cpp-language-and-standard-libraries)
* [Tools for Visual C++ Development](https://docs.microsoft.com/en-us/cpp/ide/ide-and-tools-for-visual-cpp-development)
* [Smart Pointers](https://docs.microsoft.com/en-us/cpp/cpp/smart-pointers-modern-cpp)
* [ComPtr](https://github.com/Microsoft/DirectXTK/wiki/ComPtr)

The tutorial assumes the reader is already familiar with the DirectX 12 API, and is an expert in graphics programming. If you are already an expert in Direct3D 11 but are new to the DirectX 12 API, then you should start by reviewing the _Direct3D 12 Programming Guide_ on [Microsoft Docs](https://docs.microsoft.com/en-us/windows/desktop/direct3d12/directx-12-programming-guide) as well as the official samples on [GitHub](https://github.com/Microsoft/DirectX-Graphics-Samples/).

* [Getting Started with Direct3D 12](https://blogs.msdn.microsoft.com/chuckw/2016/09/15/getting-started-with-direct3d-12/)
* [DirectX 12: DirectX 11 to DirectX 12 porting guide ](https://www.youtube.com/watch?v=BV64mdOCgZo) (YouTube video)

> Note that Direct3D 12 and _DirectX Tool Kit_ are not Windows Runtime (aka "WinRT") components, so we do not make use of the C++/CX language extensions or the ``/ZW`` switch. _DirectX Tool Kit_ is a 'pure' C++ library, which is why it's not directly usable by Visual Basic, C# or HTML+JavaScript applications.

# Error handling
One thing that many C++ developers, particularly game developers, may not be all that familiar with is "C++ Exception Handling". This is distinct from "Structured Exception Handling" (SEH) which some developers have seen in the past, and can leave an unfavorable impression of C++ EH. On both ARM and x64 native platforms, C++ EH is very efficient, although the x86 32-bit implementation does have some quirks. In any case, _DirectX Tool Kit_ uses C++ Exception Handling for most error conditions, just as the Standard Template Library (STL) does and the standard behavior of the operator ``new``.

* [Errors and Exception Handling](https://docs.microsoft.com/en-us/cpp/cpp/errors-and-exception-handling-modern-cpp)
* [C++ Exception Handling](https://docs.microsoft.com/en-us/cpp/cpp/cpp-exception-handling)
* [Exception Handling (Debugging)](https://docs.microsoft.com/en-us/visualstudio/debugger/managing-exceptions-with-the-debugger)
* [ThrowIfFailed](https://github.com/Microsoft/DirectXTK/wiki/ThrowIfFailed)

For debugging exceptions thrown by the _DirectX Tool Kit_, you should enable the checkbox next to ``std::exception`` in the Visual Studio Exception Settings dialog (_Debug_ -> _Windows_ -> _Exception Settings_). It's not on by default. Then select the "C++ Exceptions" line, click the PLUS button, and type ``DirectX::com_exception`` to add that one. If working with the [Direct3D VS Game templates](https://github.com/walbourn/directx-vs-templates) you should do this once more typing ``DX::com_exception``.

![Exception Settings](https://github.com/Microsoft/DirectXTK/wiki/images/DebugExcept.PNG)

> For some more detail on how the Visual Studio debugger deals with exceptions, read [this](https://blogs.msdn.microsoft.com/visualstudioalm/2015/01/07/understanding-exceptions-while-debugging-with-visual-studio/) blog post.

# Audience
These tutorials are written with game development in mind as the target application since games are an excellent fit for the 'immersive DirectX app' model. DirectX 12 can also be used for non-game applications. The reader is assumed to be an expert in Direct3D programming and have a basic understanding of the DirectX 12 API.

# Software Setup
For learning purposes, these instructions are going to focus on the following setup:

* Visual Studio 2015 [Update 3](https://blogs.msdn.microsoft.com/chuckw/2016/06/27/visual-studio-2015-update-3/) or Visual Studio 2017 ([15.7 update](https://blogs.msdn.microsoft.com/chuckw/2018/05/07/vs-2017-15-7-update/) or [15.8 update](https://blogs.msdn.microsoft.com/chuckw/2018/08/16/vs-2017-15-8-update/)) Community, Professional, Premium, or Ultimate
* Windows 10 SDK (14393 or 17134)
* Windows 10 (April 2018 Update a.k.a. Version 1803 is recommended)

We will be using a Win32 desktop application project template, but all these techniques and APIs apply to Universal Windows Platform (UWP) apps and Xbox One XDK apps as well.

> There is no need to install the legacy DirectX SDK to use _DirectX Tool Kit_. The DirectX SDK is [deprecated](https://docs.microsoft.com/en-us/windows/desktop/directx-sdk--august-2009-), and has no DirectX 12 material. Since the DirectX Tool Kit for DirectX 12 projects are built with ``_WIN32_WINNT`` set to ``0x0A00``, _DirectX Tool Kit for Audio_ will make use of XAudio 2.9 which is included with Windows 10 and the Windows 10 SDK. There is also no need to use the ``DXSDK_DIR`` environment variable. This was only used by the legacy DirectX SDK and by an early DirectX 12 SDK Beta. The DirectX 12 headers & libraries are part of the standard Windows 10 SDK.

## Visual Studio 2015
Be sure to install Visual C++ which requires using the _Custom_ install as it's not part of the _Typical_ install.

![VS C++ Tools](https://github.com/Microsoft/DirectXTK12/wiki/images/VSCppToolsInstall.png)

You also need to select the "Tools and Windows 10 SDK" feature under "Universal Windows App Development Tools" even if you are just planning to build Win32 desktop apps.

![VS Windows 10 Tools](https://github.com/Microsoft/DirectXTK12/wiki/images/VSWindows10ToolsInstall.png)

See the Visual C++ Team Blog posts on the [toolset](http://blogs.msdn.com/b/vcblog/archive/2015/07/24/setup-changes-in-visual-studio-2015-affecting-c-developers.aspx) and [Windows 10 SDK](https://blogs.msdn.microsoft.com/vcblog/2015/07/29/developing-for-windows-10-with-visual-c-2015/) for further details.

## Visual Studio 2017
When using the [new lightweight installer](https://blogs.msdn.microsoft.com/vcblog/2016/08/22/the-lightweight-visual-studio-15-installer/) be sure to select the appropriate workloads. Here are the recommended options to select:

* Workload: _Game development with C++_
* Workload: _Desktop development with C++_
* Workload: _Universal Windows Platform development_
* Optional component: _C++ Universal Windows Platform tools_

> Note that Xbox One XDK developers also need to include the optional component _Windows 8.1 SDK and UCRT SDK_

# Utility Header

The ``D3DX12.H`` utility header is not part of the Windows 10 SDK. It's commonly used in DirectX 12 C++ programming, and is included as part of a number of templates including the [Direct3D Game Visual Studio templates](https://github.com/walbourn/directx-vs-templates/wiki) used for this tutorial. It's not actually required for DirectX 12 development, but it does contain useful helper code. You can obtain the latest version of this utility header from [GitHub](https://github.com/Microsoft/DirectX-Graphics-Samples/tree/master/Libraries/D3DX12). See [D3DX12](https://github.com/Microsoft/DirectXTK12/wiki/DirectXHelpers#direct3d-12-core-helpers) for more details.

# Samples

For a quick introduction to DirectX 12 programming, take a look at the [Introductory Graphics](https://github.com/Microsoft/Xbox-ATG-Samples#introductory-graphics) samples on [Xbox-ATG-Samples](https://github.com/Microsoft/Xbox-ATG-Samples).

* Basic drawing: SimpleTriangle12
* Basic texturing: SimpleTexture12
* Basic lighting: SimpleLighting12
* DirectCompute: SimpleCompute12
* Tessellation: SimpleBezier12
* Instancing: SimpleInstancing12
* Multisample Antialiasing: SimpleMSAA12

# Tutorials

* [[The basic game loop]]
* [[Adding the DirectX Tool Kit]]

## Graphics

* [[Sprites and textures]]
* [[Drawing text]]
* [[Simple rendering]]
* [[3D shapes]]
* [[Rendering a model]]
* [[Using advanced shaders]]
* [[Using HDR rendering]]

## Input, Math, Audio
For materials on using DirectX Tool Kit's Input, Math, and Audio support, see the DirectX Tool Kit for DirectX 11 [tutorials](https://github.com/Microsoft/DirectXTK/wiki/Getting-Started) as all those types and classes are identical.

# Resources

[Dual-use Coding Techniques for Games](http://blogs.msdn.com/b/chuckw/archive/2012/09/17/dual-use-coding-techniques-for-games.aspx)  
[C++ Core Guidelines](https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md)
