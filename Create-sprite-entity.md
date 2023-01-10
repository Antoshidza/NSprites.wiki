Lastly we just need to create proper entity. It is simple as this:
```csharp
// initialize sprite entity with all needed components for rendering
entityManager.AddSpriteRenderComponents(spriteEntity, renderID);
// WorldPosition2D and SpriteColor are example client's components
entityManager.AddComponentData(new WorldPosition2D());          
entityManager.AddComponentData(new SpriteColor(Color.White));
```
> Note: `EntityManager.AddSpriteRenderComponents` method required because entity should have some internal components like it described [here](https://github.com/Antoshidza/NSprites/wiki/Property-update-modes#recommendations).

### Problems with baking
Since bakers have no API to add chunk components there is no way to implement extensions methods for adding required components. So for now I would recommend to implement baking system which will add components through query.
```csharp
[BurstCompile]
[WorldSystemFilter(WorldSystemFilterFlags.BakingSystem)]
private partial struct SpriteRendererBakingSystem : ISystem
{
    [TemporaryBakingType]
    public struct AddNSpritesComponentsRequest : IComponentData {}

    private EntityQuery _query;

    public void OnCreate(ref SystemState state)
    {
        _query = state.GetEntityQuery
        (
            new EntityQueryDesc
            {
                All = new ComponentType[] { ComponentType.ReadOnly<AddNSpritesComponentsRequest>() }, // here is your's trigger component
                Options = EntityQueryOptions.IncludePrefab
            }
        );
    }

    public void OnDestroy(ref SystemState state) {}

    public void OnUpdate(ref SystemState state)
    {
        // add sprite render components to each entity which will be registered as sprite
        state.EntityManager.AddSpriteRenderComponents(_query);
    }
}
```