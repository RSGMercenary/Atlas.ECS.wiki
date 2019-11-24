## What are Entities?
Entities in Atlas are `AtlasEntity` instances that implement the `IEntity` interface. `IEntity` provides properties and methods for:
* `GlobalName`: Finding an `IEntity` by its global name in its `IEngine`.
* `LocalName`: Finding an `IEntity` by its local name in its parent `IEntity`.
* Hierarchies: Adding/removing children, changing parents, and ordering siblings.
* Components: Adding/removing `IComponents` to change gameplay behavior.
* Sleeping: Activating/deactivating during gameplay, and whether they're dependent on their parent to sleep.
* And more!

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