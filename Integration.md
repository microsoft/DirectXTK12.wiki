# Adding to a VS solution
## Using project-to-project references
In your application's solution, right-click on the Solution and use **Add \ Existing Project...** to add the appropriate ``.vcxproj`` file to your solution.

<table>
 <tr>
  <td>DirectXTK_Desktop_2026</td>
  <td>Windows desktop applications for Windows 10/Windows 11 building with VS 2026 Community, Professional or higher with the latest installed Windows SDK.</td>
 </tr>
</table>

<table>
 <tr>
  <td>DirectXTK_Desktop_2022_Win10</td>
  <td>Windows desktop applications for Windows 10/Windows 11 building with VS 2022 Community, Professional or higher with the latest installed Windows SDK.</td>
 </tr>
 <tr>
  <td>DirectXTK_Windows10_2022</td>
  <td>Universal Windows Platform (UWP) apps building with VS 2022 with the latest installed Windows SDK.</td>
 </tr>
 <tr>
  <td>DirectXTK_GDK_2022</td>
  <td>Windows 10, Windows 11, and Xbox games building with VS 2022 using the <a href="https://aka.ms/gamedevdocs">Microsoft GDK</a>.</td>
 </tr>
 <tr>
  <td>DirectXTK_GDKX_2022</td>
  <td>Xbox games building with VS 2022 using the <a href="https://aka.ms/gamedevdocs">Microsoft GDK</a>.</td>
 </tr>
 <tr>
  <td>DirectXTK_GDKW_2022</td>
  <td>Windows 10, Windows 11 building with VS 2022 using the <a href="https://aka.ms/gamedevdocs">Microsoft GDK</a> for x64 and ARM64.</td>
 </tr>
</table>

> For VS 2022, use of the [17.12](https://walbourn.github.io/vs-2022-update-12/) is required as all previous versions are no longer supported.

In your application's project, right-click on the **Project** and use "References...", then "Add New Reference...", and then check the DirectXTK12 project name and click OK.

In your application's project settings, on the "C++ / General" page set Configuration to "All Configurations", set Platform to "All Platforms", and then add the relative path to `DirectXTK12\inc;`--assuming you have the DirectXTK12 folder in the same directory as your ``sln`` file, it should be `$(SolutionDir)\DirectXTK12\inc;`--to the _Additional Include Directories_ properties. Click Apply.

![Settings dialog](https://github.com/Microsoft/DirectXTK12/wiki/images/settingsAID.PNG)

> All DirectXTK12 projects are built to require Windows 10, so _DirectX Tool Kit for Audio_ is included which makes use of XAudio 2.9, built into Windows 10, Windows 11, and Windows SDK.

See also the [Visual C+ Team Blog](https://devblogs.microsoft.com/cppblog/flexible-project-to-project-references/)

## Using NuGet package manager
Alternatively you can use[ NuGet](https://docs.microsoft.com/nuget/what-is-nuget) to install one of the DirectX Tool Kit packages. Use *Project / Manage NuGet Packages...* then select "Browse", make sure the _Package source_ is set to "nuget.org", and search for "DirectXTK12".

<table>
 <tr>
  <td><a href="https://www.nuget.org/packages/directxtk12_desktop_win10/">directxtk12_desktop_win10</a></td>
  <td>This NuGet is configured for Windows desktop C++ applications building for Windows 10/Windows 11 with VS 2022 or VS 2026 Community/Professional or higher. <i>This packages includes ARM64 binaries.</i></td>
 </tr>
 <tr>
  <td><a href="https://www.nuget.org/packages/directxtk12_uwp/">directxtk12_uwp</a></td>
  <td>This NuGet is configured for Universal Windows Platform apps for Windows 10/Windows 11 building with VS 2022 Community/Professional or higher. <i>This packages includes ARM64 binaries.</i></td>
 </tr>
</table>

You should use the NuGet interface to check for updates if you have an older version installed.

### Archived
This package is no longer supported:

* [Windows desktop app using VS 2019](https://www.nuget.org/packages/directxtk12_desktop_2019)
* [Windows desktop app using VS 2017](https://www.nuget.org/packages/directxtk12_desktop_2017)
* [Windows desktop app using VS 2015](https://www.nuget.org/packages/directxtk12_desktop_2015)

## Using the vcpkg C++ library manager
The _DirectX Tool Kit_ is also available through the [vcpkg](https://github.com/microsoft/vcpkg) C++ Library Manager.

Using 'manifest-mode' is the recommended way to integrate VCPKG into your project. See [d3d12game_vcpkg](https://github.com/walbourn/directx-vs-templates/tree/main/d3d12game_vcpkg) for an example.

For 'system-wide' access, use:

```
vcpkg install directxtk12
```

For the 64-bit version of the library, use:

```
vcpkg install directxtk12:x64-windows
```

For the Universal Windows Platform (UWP) versions, use:

```
vcpkg install directxtk12:x64-uwp
```

> ``arm``, ``arm64``, ``arm64ec``, ``x86``, ``x64``, ``windows``, ``windows-static``, ``windows-static-md``, and ``uwp`` triplets are supported.

> Windows Subsystem for Linux (i.e. ``arm64-linux`` and ``x64-linux``) is not supported.

The **vcpkg** port supports five optional features. The default is to build with *DirectX Tool Kit for Audio* support.

* ``tools``: Installs MakeSpriteFont and xwbtool command-line tools
* ``spectre``: Builds the library with Spectre-mitigation enabled
* ``xaudio2-8`` Use XAudio 2.8 for Windows 8.1 or later support
* ``xaudio2-9`` Use XAudio 2.9 for Windows 10/Windows 11
* ``xaudio2redist`` Use the XAudio2Redist for Windows 8.1 or later support

For XAudio2Redist rather than the default *xaudio2-9*, use:

```
vcpkg install directxtk12[core,xaudio2redist]:x64-windows
```

For Xbox Series X|S with the *Microsoft GDK with Xbox Extensions* installed:

```
./vcpkg install directxtk12:x64-xbox-scarlett
```

For Xbox One with the *Microsoft GDK with Xbox Extensions* installed:

```
./vcpkg install directxtk12:x64-xbox-xboxone
```

> If using vcpkg+MSBuild integration and the DLL versions of the libraries (i.e. not the *-static* triplets), you will need to manually define the preprocessor symbol `DIRECTX_TOOLKIT_IMPORT` or you will get link errors. This is automatically set for CMake integration when using CMake targets.

# CMake

You can reference the *DirectX Tool Kit* CMake package using:

```
find_package(directxtk12 CONFIG REQUIRED)

target_link_libraries(foo Microsoft::DirectXTK12)
```

If using *vcpkg C++ Package Manager*, then you add the ``CMAKE_TOOLCHAIN_FILE`` path to ``vcpkg\scripts\buildsystems\vcpkg.cmake``. If not using *vcpkg*, you need to provide a per-configuration path to the installed location in the ``directxtk12_DIR`` variable. Otherwise the ``find_package`` will fail.

![vcpkg toolchain setting](https://github.com/Microsoft/DirectXTK12/wiki/images/cmakevcpkg.png)

With Visual Studio 2022 Update 6 or later, VCPKG is available via **Microsoft.VisualStudio.Component.Vcpkg**. Use of 'manifest-mode' is recommended. See [d3d12game_vcpkg](https://github.com/walbourn/directx-vs-templates/tree/main/d3d12game_vcpkg) for an example.

> There are ``CMakePresets.json`` files available for the CMake projects on [directx-vs-templates](https://github.com/walbourn/directx-vs-templates) that use the ``VCPKG_ROOT`` environment variable to locate the VCPKG install directory. See the commented out code in ``CMakeLists.txt``, ``Game.cpp``, ``Game.h``, and ``pch.h`` as well.

