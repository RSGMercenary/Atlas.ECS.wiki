## What are Entities?
Entities in Atlas are `AtlasEntities` that implement the `IEntity` interface.

## The Scenegraph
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