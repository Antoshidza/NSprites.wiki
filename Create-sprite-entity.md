Lastly we just need to create proper entity. It is simple as this:
```csharp
// initialize sprite entity with all needed components for rendering
entityManager.AddSpriteRenderComponents(spriteEntity, renderID);
// WorldPosition2D and SpriteColor are example client's components
entityManager.AddComponentData(new WorldPosition2D());          
entityManager.AddComponentData(new SpriteColor(Color.White));
```
> Note: `entityManager.AddSpriteRenderComponents` method required because entity should have some internal components like it described [here](https://github.com/Antoshidza/NSprites/wiki/Property-update-modes#recommendations).