If you are new to DirectX, the place to start is the DirectX Tool Kit for DirectX 11 [tutorials](https://github.com/Microsoft/DirectXTK/wiki/Getting-Started). DirectX 12 is an expert API which builds on knowing the ins & outs of DirectX 11.  If you are new to the DirectX Tool Kit but already known Direct3D 12, then you probably should still review the original tutorials.

# Background
This tutorial assumes the reader is familiar with the basics of C++ programming using Microsoft Visual C++, including writing code, building applications, and basic debugging. Coding conventions here will make use of C++11 language features such as ``nullptr``, ``auto``, simple _lambdas_  (aka anonymous functions), and the standard smart-pointer ``std::unique_ptr`` / ``std::make_unique<T>()``, but will generally be otherwise 'core' C++.

* [C++ Language and Standard Libraries](http://msdn.microsoft.com/en-us/library/hh875057.aspx)
* [Tools for Visual C++ Development](http://msdn.microsoft.com/en-us/library/hh967574.aspx)
* [Smart Pointers](http://msdn.microsoft.com/en-us/library/hh279674.aspx)
* [ComPtr](https://github.com/Microsoft/DirectXTK/wiki/ComPtr)

The tutorial assumes the reader is already familiar with the DirectX 12 API, and is an expert in graphics programming.

> Note that Direct3D 11 and _DirectX Tool Kit_ are not Windows Runtime (aka "WinRT") components, so we do not make use of the C++/CX language extensions or the ``/ZW`` switch. _DirectX Tool Kit_ is a 'pure' C++ library, which is why it's not directly usable by Visual Basic, C# or HTML+JavaScript applications.

# Error handling
One thing that many C++ developers, particularly game developers, may not be all that familiar with is "C++ Exception Handling". This is distinct from "Structured Exception Handling" (SEH) which some developers have seen in the past, and can leave an unfavorable impression of C++ EH. On both ARM and x64 native platforms, C++ EH is very efficient, although the x86 32-bit implementation does have some quirks. In any case, _DirectX Tool Kit_ uses C++ Exception Handling for most error conditions, just as the Standard Template Library (STL) does and the standard behavior of the operator ``new``.

* [Errors and Exception Handling](http://msdn.microsoft.com/en-us/library/hh279678.aspx)
* [C++ Exception Handling](http://msdn.microsoft.com/en-us/library/4t3saedz.aspx)
* [Exception Handling (Debugging)](http://msdn.microsoft.com/en-us/library/x85tt0dd.aspx)
* [ThrowIfFailed](https://github.com/Microsoft/DirectXTK/wiki/ThrowIfFailed)

# Audience
These tutorials are written with game development in mind as the target application since games are an excellent fit for the 'immersive DirectX app' model. Keep in mind, however, that the majority of the functionality in the _DirectX Tool Kit_ is applicable to DirectX graphics programming in general for both game and non-game applications.