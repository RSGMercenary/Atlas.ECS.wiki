## Basic Setup
Basic Atlas setup can be done in 2 simple lines.
```
var root = new AtlasEntity(true);
var engine = root.AddComponent<IEngine, AtlasEngine>(new AtlasEngine());
```
* `var root = new AtlasEntity(true);` creates an `IEntity` that will be the root of the scenegraph. A constructor value of `true` creates a root `IEntity`.
* `var engine = root.AddComponent<IEngine, AtlasEngine>(new AtlasEngine());` adds an `IEngine` component to the root `IEntity`.
* Since all `IComponents` listen for `IEntities` managing them - and `IEngines` are `IComponents` - the `IEngine` automatically adds the root `IEntity` to its managed `IEntities`. The `IEngine` then listens for any scenegraph changes and adds/removes `IEntities` automatically.

The `AtlasEngine` class provides very basic `ISystem`/`IFamily` instantiation.
* Systems
  * `protected virtual ISystem CreateSystem(Type type)`
  * Instantiates an `ISystem` from the given `Type`.
* Families
  * `protected virtual IFamily<TFamilyMember> CreateFamily<TFamilyMember>()`
  * Instantiates an `IFamily<TFamilyMember>` from the given `TFamilyMember` `Type`.

## Advanced Setup
It is highly recommended that `AtlasEngine` be sub-classed to have `protected virtual ISystem CreateSystem(Type type)` overridden to provide more robust support for `ISystem` key/value pairing. This will allow your game to - for example - request an `IRenderSystem` which your sub-classed `IEngine` can then provide a custom implementation, depending on a configuration file that maps interfaces to classes.

## The Scenegraph
Once the root is setup, you can start adding other entities to your scenegraph.
```
var parent = root.AddChild(new AtlasEntity());
parent.AddChild(new AtlasEntity("Child1"));
parent.AddChild(new AtlasEntity("Child2"));
```
Atlas lets you alter the scenegraph however you'd like to fit your game's specific needs.

## Managing Components
Any entity included in the scenegraph is effectively being managed by the engine. Any changes to components are observed and handled by the engine. Once a component is add or removed from an entity, the engine will iterate over its families to see if that entity's status with a family has changed, and then add or remove the entity accordingly.
```
var root = new AtlasEntity(true);
var engine = root.AddComponent<IEngine, AtlasEngine>(new AtlasEngine());
var entity = root.AddChild("EntityName");
entity.AddComponent<IExampleComponent>(new ExampleComponent());
```

## Update Loop
Testing the system update loop of your game is simple. An `Updater` instance is responsible for providing the `IEngine` with accurate elapsed time. The `IEngine` then handles fixed-time and variable-time update loops and iterates over systems accordingly.
```
var root = new AtlasEntity(true);
var engine = root.AddComponent<IEngine, AtlasEngine>(new AtlasEngine());
Updater updater = new Updater(engine.Update);
updater.IsRunning = true;
```
Once you start working with a framework that provides an update loop for you (i.e. MonoGame), simply add the update call to whatever update method your framework provides. 
```
protected override void Update(GameTime gameTime)
{
    engine.Update(gameTime.ElapsedGameTime.TotalSeconds);
    base.Update(gameTime);
}
```
## Managing Systems
Much like components in an entity, systems may need to be added or removed from your engine during the lifecycle of your game. Levels, HUDs, and characters may require special systems to function. But once they're no longer around, their systems should be removed as well. The `ISystemManager` component provides a way to dynamically add and remove systems from your game as needed.
```
var entity = new AtlasEntity();
var manager = entity.AddComponent<ISystemManager>(new SystemManager());
manager.AddSystem<ExampleSystem>();
```
This adds an `ISystemManager` component to an `IEntity` that informs the `IEngine` it should instantiate an `ExampleSystem`. That system will be added to the `IEngine`, request families (entities that fit a component group) from the engine, and be included in the update loop to process those entities.
* Add it to the root `IEntity` to provide permanent systems (i.e. rendering, animation, I/O) to the game throughout its entire runtime.
* Add it to a level `IEntity` to provide common systems to entities further down in the level's scenegraph. When the level is removed, so are the systems it depended on.
* Add it to a HUD `IEntity` to provide custom systems that only that HUD needs while it's on-screen.