## What are Entities?
Entities in Atlas are `AtlasEntities` that implement the `IEntity` interface.

## The Scenegraph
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