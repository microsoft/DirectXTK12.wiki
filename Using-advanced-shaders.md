In this lesson we learn about other built-in shader types and some of their uses.

# Setup
First create a new project using the instructions from the first two lessons: [[The basic game loop]] and
[[Adding the DirectX Tool Kit]] which we will use for this lesson.

# Environment mapping

Start by saving [wood.dds](https://github.com/Microsoft/DirectXTK/wiki/wood.DDS) and [cubemap.dds](https://github.com/Microsoft/DirectXTK/wiki/cubemap.dds) into your new project's directory, and then from the top menu select **Project / Add Existing Item....** Select "wood.dds" and click "OK". Repeat for "cubemap.dds"

> UNDER CONSTRUCTION

# More to explore

* The [[NormalMapEffect]] is similar to the [[BasicEffect]] with the addition of a [normal texture map](https://en.wikipedia.org/wiki/Normal_mapping) and an optional [specular texture map](https://en.wikipedia.org/wiki/Specularity). This requires the input layout to contain vertex _tangents_ which can be included when exporting an ``.SDKMESH`` via the [Content Exporter](http://go.microsoft.com/fwlink/?LinkId=226208) (see ``-normalmaps``), or can be computed using [DirectXMesh](https://github.com/Microsoft/DirectXMesh).

* [[DualTextureEffect]] is used to render a material with two textures applied. This requires the input layout to contain a second set of _texture coordinates_. This does not perform vertex or per-pixel lighting, as the second texture is most often a [lightmap](https://en.wikipedia.org/wiki/Lightmap) with statically computed lighting information.  ``.SDKMESH`` and the [Content Exporter](http://go.microsoft.com/fwlink/?LinkId=226208) support exporting light-mapped models which utilize this effect (see ``-lightmaps``).

* The [[AlphaTestEffect]] is used to perform pixel rejection based on an alpha reference value and function selection. It's primarily to implement techniques that relied on legacy Direct3D 9 alpha testing render state. This effect is independent of the depth/stencil testa set in ``D3D12_DEPTH_STENCIL_DESC.DepthFunc`` and ``StencilFunc``.

# Further reading 

DirectX Tool Kit docs [[Effects]]