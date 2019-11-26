## What are System Managers?
`AtlasSystemManagers` are components that add or remove systems within the engine for an aspect of your game. Much like components in an entity, systems may need to be added or removed during the lifecycle of your game. Levels, HUDs, and characters may require special systems to function. But once they're no longer around, their systems should be removed as well. The `ISystemManager` component provides a way to dynamically add and remove systems from your game as needed.
```
var entity = new AtlasEntity();
var manager = entity.AddComponent<ISystemManager, AtlasSystemManager>();
manager.AddSystem<ExampleSystem>();
```
This adds an `ISystemManager` component to an `IEntity` that informs the `IEngine` it should instantiate an `ExampleSystem`. That system will be added to the `IEngine`, request families (entities that fit a component group) from the engine, and be included in the update loop to process those entities.
* Add it to the root `IEntity` to provide permanent systems (i.e. rendering, animation, I/O) to the game throughout its entire runtime.
* Add it to a level `IEntity` to provide common systems to entities further down in the level's scenegraph. When the level is removed, so are the systems it depended on.
* Add it to a HUD `IEntity` to provide custom systems that only that HUD needs while it's on-screen.