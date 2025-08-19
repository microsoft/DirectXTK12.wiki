|[[DirectXTK]]|[[Effects]]|
|---|---|

This abstract interface allows setting rendering matrices. This interface is implemented by all built-in effects, but is not required for all effects (i.e. a valid effect can implement [[IEffect]] and not implement _IEffectMatrices_).

```cpp
class IEffectMatrices
```

# Usage

## Obtaining the interface

There are two methods used in _DirectX Tool Kit_. For simple cases, just maintain a reference directly to the desired effect class:

```cpp
std::shared_ptr<BasicEffect> effect;

...

effect->SetWorld( world );
effect->SetView( view );
effect->SetProjection( projection );
```

If you are setting all three matrices at once, you can use:

```cpp
effect->SetMatrices(world, view, projection);
```

For more general cases where a number of effect classes can be in use (such as [[Model]] which uses a mix of _BasicEffect_, _DualTextureEffect_, and/or _SkinnedEffect_), use [Run-Time Type Information](https://wikipedia.org/wiki/Run-time_type_information) (RTTI) to obtain the interface.

```cpp
std::shared_ptr<IEffect> effect;

...

auto imatrices = dynamic_cast<IEffectMatrices*>( effect.get() );
if ( imatrices )
{
    imatrices->SetMatrices( world, view, projection );
}
```

> For the specific case of _IEffectMatrices_, you _could_ try to make the assumption that all effects in use implement _IEffectMatrices_ and make use of a ``reinterpret_cast<>`` or old-school C-style cast instead of ``dynamic_cast<>``, however this will not work since ``IEffectMatrices`` is not derived from ``IEffect``. You would have to assume a specific class of effect instead.

## Setting matrices
The matrices used by effects can be left-handed or right-handed coordinates, but are always in row-major form.

As an optimization, most shaders actually consume matrices in column-major form, so effects implementations will transpose them as needed when setting them into the constant buffer.

The effects implementations will lazily update various computations (such as inverses and concatenations of matrices), so that changing only one of the three matrices can be less computationally expensive than changing all three.

Most _BasicEffect_ shaders make no particular distinction between the _view_, and _projection_ matrices. You can, for example, provide the combined ``view*projection`` matrix with **SetProjection** and leave the others identity with the same results.

The _BasicEffect_ shaders require the _world_ matrix to be distinct from the _view_ and _projection_ matrices for doing proper transforms of normals into world coordinates.

# Implementing the interface

These methods must be defined by classes that implement this interface:

```cpp
void XM_CALLCONV SetWorld(FXMMATRIX value) override;
void XM_CALLCONV SetView(FXMMATRIX value) override;
void XM_CALLCONV SetProjection(FXMMATRIX value) override;
void XM_CALLCONV SetMatrices(FXMMATRIX world, CXMMATRIX view, CXMMATRIX projection) override;
```

> The interface supports move semantics, but not copy semantics.

# Exceptions

The built-in effect implementation of these methods do not throw C++ exceptions.
