https://go.microsoft.com/fwlink/?LinkID=615561

[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/8940/badge)](https://www.bestpractices.dev/projects/8940)

[![GitHub All Releases](https://img.shields.io/github/downloads/Microsoft/DirectXTK12/total?style=for-the-badge) ![GitHub Release Date](https://img.shields.io/github/release-date/Microsoft/DirectXTK12?style=for-the-badge)](https://github.com/microsoft/DirectXTK12/releases/latest)

[![Nuget UWP](https://img.shields.io/nuget/dt/directxtk12_uwp?label=NuGet%20%28UWP%29&style=for-the-badge)](https://www.nuget.org/packages/directxtk12_uwp/) [![Nuget Win10](https://img.shields.io/nuget/dt/directxtk12_desktop_win10?label=NuGet%20%28Win10%29&style=for-the-badge)](https://www.nuget.org/packages/directxtk12_desktop_win10/)

![GitHub last commit](https://img.shields.io/github/last-commit/Microsoft/DirectXTK12?style=for-the-badge)
![Code size](https://img.shields.io/github/languages/code-size/Microsoft/DirectXTK12?style=for-the-badge)
![Vcpkg Version](https://img.shields.io/vcpkg/v/directxtk12?style=for-the-badge)
![WinGet Package Version](https://img.shields.io/winget/v/Microsoft.DirectX.ToolKit.MakeSpriteFont?style=for-the-badge&label=winget)

![Azure DevOps VS 2022](https://img.shields.io/azure-devops/build/mscodehub/277d2b26-d083-4ea6-b14c-bc4331b6d93b/2156?label=BUILD%20%28VS%202022%29&style=for-the-badge)
![GitHub Actions test suite VS 2022/VS2026](https://img.shields.io/github/actions/workflow/status/Microsoft/DirectXTK12/test.yml?style=for-the-badge&label=BUILD%20(VS%202026))
![GitHub Actions native arm64 build](https://img.shields.io/github/actions/workflow/status/Microsoft/DirectXTK12/arm64.yml?style=for-the-badge&label=BUILD%20(ARM64))

![Azure DevOps GDK](https://img.shields.io/azure-devops/build/mscodehub/277d2b26-d083-4ea6-b14c-bc4331b6d93b/2158?label=BUILD%20%28GDK%20VS%202022%29&style=for-the-badge) 

![Azure DevOps CMake](https://img.shields.io/azure-devops/build/mscodehub/277d2b26-d083-4ea6-b14c-bc4331b6d93b/2159?label=BUILD%20%28CMake%29&style=for-the-badge)
![Azure DevOps CMake Latest](https://img.shields.io/azure-devops/build/mscodehub/277d2b26-d083-4ea6-b14c-bc4331b6d93b/2160?label=BUILD%20%28CMake%20VS%202022%29&style=for-the-badge)
![Azure DevOps MinGW](https://img.shields.io/azure-devops/build/mscodehub/277d2b26-d083-4ea6-b14c-bc4331b6d93b/2161?label=BUILD%20%28MinGW%29&style=for-the-badge)

![Azure DevOps test suite build VS 2022](https://img.shields.io/azure-devops/build/mscodehub/277d2b26-d083-4ea6-b14c-bc4331b6d93b/2163?label=BUILD%20%28TEST%20SUITE%20VS%202022%29&style=for-the-badge)

![GitHub Actions Workflow Build Verification Test x64](https://img.shields.io/github/actions/workflow/status/Microsoft/DirectXTK12/bvt.yml?style=for-the-badge&label=BVT%20(x64))
![GitHub Actions Workflow Build Verification Test arm64](https://img.shields.io/github/actions/workflow/status/Microsoft/DirectXTK12/arm64bvt.yml?style=for-the-badge&label=BVT%20(ARM64))
![GitHub Actions Workflow using VCPKG](https://img.shields.io/github/actions/workflow/status/Microsoft/DirectXTK12/vcpkg.yml?style=for-the-badge&label=VCPKG)
![GitHub Actions Workflow Super-Linter](https://img.shields.io/github/actions/workflow/status/Microsoft/DirectXTK12/lint.yml?style=for-the-badge&label=LINT)

![DirectX Logo](https://github.com/Microsoft/DirectXTK12/wiki/X_jpg.jpg)The **DirectX Tool Kit** (aka **DirectXTK12**) is a collection of helper classes for writing **DirectX 12** code in C++.

For an overview of the project, see these blog posts: [July 2016](https://walbourn.github.io/directx-tool-kit-for-directx-12/), [September 2021](https://walbourn.github.io/latest-news-on-directx-tool-kit/), and [October 2021](https://walbourn.github.io/directx-tool-kit-vertex-skinning-update/).

For an overview of *DirectX Tool Kit for Audio*, see these blog posts: [December 2013](https://walbourn.github.io/directx-tool-kit-for-audio/) and [May 2020](https://walbourn.github.io/directx-tool-kit-for-audio-updates-and-a-direct3d-9-footnote/).

For some recent changes to this project, see [this blog post](https://walbourn.github.io/github-project-updates-2025/).

[[Getting Started]]

[[Integration]]

[[DirectXTK]] library

[[Samples]]

[Game Gallery](https://github.com/microsoft/DirectXTK/wiki/Game-Gallery)

[[Resources]]

[[Utilities]]

# DirectX 11
DirectX 11 is supported on Windows 8.1, Windows 10, and Windows 11. Use of DirectX 11 for beginners is highly recommended. A version of _DirectX Tool Kit for DirectX 11_ is available on [GitHub](https://github.com/Microsoft/DirectXTK).

# DirectX 12
DirectX 12 is an expert API for Windows 10 / Windows 11 which builds on knowing the ins & outs of DirectX 11. Both DirectX 11 and DirectX 12 provide access to the same graphics hardware features, but drive the hardware in different ways which can allow a well-optimized DirectX 12 engine to achieve much lower CPU overhead than in DirectX 11.

> Note that advanced hardware features like Shader Model 6, DirectX Raytracing, Amplification & Mesh Shaders, and other [DirectX Ultimate](https://devblogs.microsoft.com/directx/announcing-directx-12-ultimate/) features do in fact require DirectX 12 as they are not exposed in DirectX 11. The statement above is still 100% true for the core graphics functionality used by *DirectX Tool Kit*.

# NuGet

DirectX Tool Kit is also available from the NuGet Gallery:
- [Windows desktop app using VS 2022 or VS 2026](https://www.nuget.org/packages/directxtk12_desktop_win10) *includes ARM64*
- [Universal Windows Platform apps using VS 2022](https://www.nuget.org/packages/directxtk12_uwp)

# vcpkg C++ Package Manager

DirectX Tool Kit has a vcpkg installation [port](https://github.com/microsoft/vcpkg/tree/master/ports/directxtk12) as well.

# Support

For questions, consider using [Stack Overflow](https://stackoverflow.com/questions/tagged/directxtk) with the *directxtk* tag, or the [DirectX Discord Server](https://discord.gg/directx) in the *dx12-developers* or *input-and-audio* channels.

For bug reports and feature requests, please use GitHub [issues](https://github.com/microsoft/DirectXTK12/issues) for this project.

# Security

The DirectX Tool Kit library functions are invoked by client code. While effort is made to validate parameters and arguments in code, the client code is responsible for validating any relevant user-input. The primary security focus for DirectXTK is the image loading code and audio wave file loaders which process potentially untrusted content from disk/memory. When using Windows Imaging Component (WIC), that component has a strong security guarantee and validation story for security vulnerabilities. For the custom DDS, WAV, and XWB codecs, significant hardening and validation has been applied and the code is subject to file-fuzzing.

This project is subject to Microsoft's Open Source [Security Policy](https://github.com/microsoft/DirectXTK12/blob/main/SECURITY.md).

For a list of known vulnerabilities, see [GitHub](https://github.com/microsoft/DirectXTK12/security/advisories).

A [minisign](https://jedisct1.github.io/minisign/) signature file is attached to the GitHub release. To verify the signature, download the `.minisig` file and `.zip` and run:

```
minisign -Vm DirectXTK12-???.zip -P RWTzwEYN1MsFqkM7jZSD40qno+B4scRpbEYkiAvP6fpEE1D+r/IA9Dqc
```

The pre-built binaries attached to the release are Authenticode signed with the *Microsoft 3rd Party Application Component* certificate.

# Contributing

This project welcomes contributions and suggestions. Most contributions require you to agree to a Contributor License Agreement (CLA) declaring that you have the right to, and actually do, grant us the rights to use your contribution. For details, visit https://cla.opensource.microsoft.com.

When you submit a pull request, a CLA bot will automatically determine whether you need to provide a CLA and decorate the PR appropriately (e.g., status check, comment). Simply follow the instructions provided by the bot. You will only need to do this once across all repos using our CLA.

Tests for new features should also be submitted as a PR to the [Test Suite](https://github.com/walbourn/directxtk12test/wiki) repository.

Information on coding-style can be found [here](https://github.com/microsoft/DirectXTK12/wiki/Implementation).

# Code of Conduct

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/). For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.

# Trademarks

This project may contain trademarks or logos for projects, products, or services. Authorized use of Microsoft trademarks or logos is subject to and must follow [Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks/usage/general). Use of Microsoft trademarks or logos in modified versions of this project must not cause confusion or imply Microsoft sponsorship. Any use of third-party trademarks or logos are subject to those third-party's policies.

# Governance

This project currently runs on a 'single-maintainer' governance model run by Chuck Walbourn. Contributions and participation from others is encouraged, but over the years it's mostly been a solo project.

# Credits

The _DirectX Tool Kit for DirectX 11_ is the work of Shawn Hargreaves and Chuck Walbourn, with contributions from Aaron Rodriguez Hernandez and Dani Roman.

The _DirectX Tool Kit for DirectX 12_ is the work of Pete Lewis, Justin Saunders, and Chuck Walbourn based heavily on the DirectX Tool Kit for DirectX 11.

Thanks to Shanon Drone for the SDKMESH file format.

Thanks to Adrian Tsai for the geodesic sphere implementation.

Thanks to Garrett Serack for his help in creating the NuGet packages for DirectX Tool Kit.

Thanks to Pete Lewis and Justin Saunders for the normal-mapped and PBR shaders implementation.

Thanks for Travis Johnson for the mGPU support.

Thanks to Roberto Sonnino for his help with the CMO format and the VS Starter Kit animation.

Thanks to Richie Meyer for their contribution of Xbox PIX custom memory and type allocation tracking events support.

Thanks to Andrew Farrier and Scott Matloff for their on-going help with code reviews.
