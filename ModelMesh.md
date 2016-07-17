This class is part of the [[Model]] hierarchy. The primary purpose of this class is to be a shared container for a list of [[ModelMeshPart]] instances which are referenced by one or more instances of the Model class.

Note that Model uses a collection of ``std::shared_ptr`` instances to ModelMesh since meshes can be shared by multiple instances of Model.

# Header
    #include <Model.h>

# Initialization
ModelMesh instances are typically created by a Model loader along with the ModelMeshPart instances that make up the mesh.

# Simple drawing
Use the ``Model::Draw`` function which will call **ModelMesh::Draw** on all the meshes it contains. See [[Model]] for an example.

# Advanced drawing

> ** UNDER CONSTRUCTION **

# Metadata
In addition to the list of ModelMeshPart instances that make up the mesh, a ModelMesh also includes a _name_ (a wide-character string) for tracking and application logic.

A ModelMesh also includes bounding information for culling & collision detection in the form of a [BoundingSphere](http://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.directxcollision.boundingsphere.aspx) and a [BoundingBox](http://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.directxcollision.boundingbox.aspx).

The choice of frame-of-reference for these bounding volumes is up to the Model loader, but is typically in 'local' coordinates.