In order to render using DirectX 12, the complete description of the render state needs to be captured in a ``ID3D12PipelineState`` interface object (PSO). Compiled shaders for all stages you use are bound to the PSO at creation time. In order to share data between the HLSL shader and the CPU, the ``ID3D12RootSignature`` interface object describes how the shader expects parameters to be bound and is also part of the PSO.

# Creating root signatures

**UNDER DEVELOPMENT**

# Compile shaders

**UNDER DEVELOPMENT**

# Create pipeline state objects

**UNDER DEVELOPMENT**

# Binding

**UNDER DEVELOPMENT**

# Using Effects

In _DirectX Tool Kit for DirectX 12_, the individual [[Effects]] objects include per-device *root signature* and a per-instance *pipeline state object*. These are bound when the **Apply** method is invoked.

# Further reading

SimpleTriangle12 sample for [PC](https://aka.ms/atgsplsimpletrianglepc12), [UWP](https://aka.ms/atgsplsimpletriangleuwp12), [Xbox One XDK](https://aka.ms/atgsplsimpletriangle12)

[MSDN: Root Signatures](https://msdn.microsoft.com/en-us/library/windows/desktop/dn899208.aspx)