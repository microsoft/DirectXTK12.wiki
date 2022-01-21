|[[DirectXTK]]|
|---|

DirectX 12 requires the application explicitly support multi-GPU scenarios through multiple devices.

To support multi-GPUs, you need to create more than one Direct3D 12 device and create a [[GraphicsMemory]] instance for each one.

When creating resources or _DirectX Tool Kit_ rendering objects, you need to create one for each device and submit the draw for each. When creating [[GeometricPrimitive]] shapes or using [[Model]] loader functions, there is a defaulted ``ID3D12Device*`` parameter that is used to control which instance of [[GraphicsMemory]] is used.

# Further reading

[Multi-Engine and Multi-Adapter Synchronization](https://docs.microsoft.com/en-us/windows/desktop/direct3d12/mulit-engine-and-multi-gpu-synchronization)

[Explicit DirectX 12 MultiGPU, the Affinity Layer helper library, and your game](https://devblogs.microsoft.com/directx/2016/07/13/explicit-directx-12-multigpu-the-affinity-layer-helper-library-and-your-game/)

[Multi-Adapter Support in DirectX* 12](https://software.intel.com/en-us/articles/multi-adapter-support-in-directx-12) (Intel)

[GDC 2016: Explicit Multi GPU Programming with DirectX 12](http://twvideo01.ubm-us.net/o1/vault/gdc2016/Presentations/Juha_Sjoholm_DX12_Explicit_Multi_GPU.pdf) (PDF, nVidia)
