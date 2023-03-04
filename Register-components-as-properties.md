First of all to let system render anything we need to send data to GPU. System does this using `ComputeBuffer`. So we need to tell system which entity component contains data related to render process. Such components should be blittable. You can use types below inside components:
| int | float |
| :------ | :------ |
| int2 | float2 |
| int3 | float3 |
| int4 | float4 |
| int2x2 | float2x2 |
| int3x3 | float3x3 |
| int4x4 | float4x4 |

Matrix types are only square because HLSL only supports those.

## **How to register component as render property**

### Using `InstancedPropertyComponent` attribute
```csharp
// ...
[assembly: InstancedPropertyComponent(typeof(WorldPosition2D), "_pos2D", PropertyFormat.Float2)]
// ...
public struct WorldPosition2D : IComponentData
{
    public float2 value;
}
```
All components marked with this attribute will be gathered automatically using reflection. So this is the most handy one way to do it.
> Note: attribute use assembly level to let client mark components which are outside from local assembly.

### Using `RenderArchetypeStorage.BindComponent` method
Though you can do all things by yourself if you want
```csharp
// access to system singleton to register data
if (!SystemAPI.ManagedAPI.TryGetSingleton<RenderArchetypeStorage>(out var renderArchetypeStorage))
    return;

renderArchetypeStorage.BindComponentToShaderProperty("_pos2D", typeof(WorldPosition2D), PropertyFormat.Float2);
// or overload method
var pos2D_propID = Shader.PropertyToID("_pos2D");
renderArchetypeStorage.BindComponentToShaderProperty(pos2D_propID, typeof(WorldPosition2D), PropertyFormat.Float2);
```
***
> :grey_exclamation: Note: If entity being rendered as sprite but has no declared component properties error will appear in console

> :bulb: Tip: You can use NSPRITES_PROPERTY_FALLBACK_ENABLE directive to let system write default values if no component was attached to entity

## How to use components with more than 1 field inside
You can use any data layout (from 3.0.0 version) as long as component stays blittable. Like component below:
```csharp
// ...
[assembly: InstancedPropertyComponent(typeof(SpriteColor), "_colorBuffer")]
// ...
public struct SpriteColor : IComponentData
{
    public Color color;
    public float intensity;
}
```
In shader then you need use custom struct instead of just HLSL built-in component. So instead of single `StructuredBuffer<float4>` we would define our custom struct `CustomColor`.
```hlsl
struct CustomColor
{
    float4 color;
    float intensity;
}

// ...

#if defined(UNITY_INSTANCING_ENABLED) || defined(UNITY_PROCEDURAL_INSTANCING_ENABLED) || defined(UNITY_STEREO_INSTANCING_ENABLED)
    // ...
    StructuredBuffer<CustomColor> _colorBuffer;
#endif
```