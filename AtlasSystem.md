## What are Systems?
Systems in Atlas are `AtlasSystem` instances that implement the `ISystem` interface. `ISystem` provides properties and methods for:
* `Priority`: Ordering `ISystems` within the `IEngine` to update in a predictable, sequential order.
* `TimeStep`: Determines if a `ISystem` is a fixed-time, variable-time, or event-driven process.
* `DeltaIntervalTime`: Accumulating an elapsed time before updating `IEntities`. 
* Sleeping: Activating/deactivating during gameplay.

`AtlasSystem` provides `protected` methods for setting up and customizing how a `ISystem` updates its `IFamilies`.
* AddingEngine(IEngine engine)`: Use the `engine` to call `engine.AddFamily<T>()` and add families for your system to update.
* RemovingEngine(IEngine engine)`: Use the `engine` to call `engine.RemoveFamily<T>()` and remove families for your system to update.

## Scenegraph
Scenegraph setup can be done by first creating a root.
```
var root = new AtlasEntity(true);
var engine = root.AddComponent<IEngine AtlasEngine>();
```
Once the root is setup, you can start adding other entities to your scenegraph.
```
var parent = root.AddChild(new AtlasEntity());
parent.AddChild(new AtlasEntity("Child1"));
parent.AddChild(new AtlasEntity("Child2"));
```
Atlas lets you alter the scenegraph however you'd like to fit your game's specific needs.
```
Root
  HUD
    HealthHUD
    RadarHUD
    WeaponHUD
  Player
    Torso
      Head
      Arm1
        Hand1
      Arm2
        Hand2
      Leg1
        Foot1
      Leg2
        Foot2
  Motorcycle
    Chassis
      Wheel1
      Wheel2
```
## Managing Components
Any entity included in the scenegraph is effectively being managed by the engine. Any changes to components are observed and handled by the engine. Once a component is add or removed from an entity, the engine will iterate over its families to see if that entity's status with a family has changed, and then add or remove the entity accordingly.
```
var root = new AtlasEntity(true);
var engine = root.AddComponent<IEngine>(new AtlasEngine());

var entity = root.AddChild("ExampleEntity");
entity.AddComponent<IExampleComponent>(new ExampleComponent());
```