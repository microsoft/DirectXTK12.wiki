http://go.microsoft.com/fwlink/?LinkID=615561

![DirectX Logo](https://github.com/Microsoft/DirectXTK12/wiki/X_jpg.jpg)The **DirectX Tool Kit** (aka **DirectXTK12**) is a collection of helper classes for writing **DirectX 12** code in C++.

See [this blog post](https://blogs.msdn.microsoft.com/chuckw/2016/07/18/directx-tool-kit-for-directx-12/).

[[Getting Started]]

[[DirectXTK]] library

[[Samples]]

[Resources](https://github.com/Microsoft/DirectXTK/wiki/Resources)

# DirectX 11
_DirectX Tool Kit for DirectX 11_ was formerly hosted on [CodePlex](https://directxtk.codeplex.com/). It is now hosted on [GitHub](https://github.com/Microsoft/DirectXTK). DirectX 11 is supported on Windows Vista SP2, Windows 7, Windows 8.x, and Windows 10. Use of DirectX 11 for beginners, indies, small projects, and small teams is highly recommended.

# DirectX 12
DirectX 12 is an expert API for Windows 10 which builds on knowing the ins & outs of DirectX 11. DirectX 12 is an extremely low-level API designed for graphic experts who have a solid understanding of the architecture of modern GPU hardware, and can essentially write the DirectX 11 Runtime from scratch. Both DirectX 11 and DirectX 12 provide access to the same hardware features on Windows 10, but drive the hardware in different ways which can allow a well-optimized DirectX 12 engine to achieve much lower CPU overhead than in DirectX 11.

# NuGet
DirectXTK12 is also available on NuGet
* [Universal Windows Platform apps](https://www.nuget.org/packages/directxtk12_uwp)
* [Windows desktop app using VS 2015 or VS 2017](https://www.nuget.org/packages/directxtk12_desktop_2015)

# Credits
The _DirectX Tool Kit for DirectX 11_ is the work of Shawn Hargreaves and Chuck Walbourn, with contributions from Aaron Rodriguez Hernandez, and Daniel Roman.

The _DirectX Tool Kit for DirectX 12_ is the work of Pete Lewis, Justin Saunders, and Chuck Walbourn based heavily on the DirectX Tool Kit for DirectX 11.

Thanks to Adrian Tsai for the geodesic sphere implementation.

Thanks to Garrett Serack for his help in creating the NuGet packages for DirectX Tool Kit.

Thanks to Pete Lewis and Justin Saunders for the normal-mapped and PBR shaders implementation.
