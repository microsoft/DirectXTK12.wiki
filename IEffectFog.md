|[[DirectXTK]]|[[Effects]]|
|---|---|

This abstract interface controls distance fog settings. This interface is implemented by _BasicEffect_, _AlphaTestEffect_, _DualTextureEffect_, _EnvironmentMapEffect_, _NormalMapEffect_, and _SkinnedEffect_ if created with ``EffectFlags::Fog``.

**Related tutorial:** [[Rendering a model]]

```cpp
class DirectX::IEffectFog
```

# Usage

## Obtaining the interface

There are two methods used in DirectX Tool Kit. For simple cases, just maintain a reference directly to the desired effect class:

```cpp
std::shared_ptr<BasicEffect> effect(device, EffectFlags::Fog, pd);

...

effect->SetFogStart(6);
effect->SetFogEnd(8);
effect->SetFogColor( Colors::CornflowerBlue );
```

For more general cases where a number of effect classes can be in use (such as [[Model]] which uses a mix of _BasicEffect_, _DualTextureEffect_, and/or _SkinnedEffect_), use [Run-Time Type Information](https://wikipedia.org/wiki/Run-time_type_information) (RTTI) to obtain the interface.

```cpp
std::shared_ptr<BasicEffect> effect(device, EffectFlags::Fog, pd);

...

auto ifog = dynamic_cast<IEffectFog*>( effect.get() );
if ( ifog )
{
    ifog->SetFogStart(6);
    ifog->SetFogEnd(8);
    ifog->SetFogColor( Colors::CornflowerBlue );
}
```

# Coordinate systems
The fog effects work for both right-handed and left-handed coordinate systems, but the distance settings should be negated for left-handed coordinates.

# Built-in Effect Notes

## BasicEffect, AlphaTestEffect, DualTextureEffect, EnvironmentMapEffect, NormalMapEffect, SkinnedEffect, SkinnedNormalMapEffect
These implement a simple linear fog.

# Implementing the interface

These methods must be defined by classes that implement this interface:

```cpp
void __cdecl SetFogStart(float value) override;
void __cdecl SetFogEnd(float value) override;
void XM_CALLCONV SetFogColor(FXMVECTOR value) override;
```

> The interface supports move semantics, but not copy semantics.

# Exceptions

The methods implemented by the built-in effects do not throw C++ exceptions.
