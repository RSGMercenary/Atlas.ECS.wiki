## What are Systems?
In Atlas, systems are logic classes that provide an update loop to `IFamilies` for an aspect of your game. All user-defined/sub-classed systems are derived from an abstract `AtlasSystem` class, which implement the `ISystem` interface. `ISystem` provides properties and methods for:
#### Priority
The priority of the system relative to other systems in the `IEngine`.
* `Priority`: Ordering `ISystems` within the `IEngine` to update in a predictable, sequential order.
* `TimeStep`: Determines if a `ISystem` is a fixed-time, variable-time, or event-driven process.
* `DeltaIntervalTime`: Accumulating an elapsed time before updating `IEntities`. 
* Sleeping: Activating/deactivating during gameplay.
* And more!

Most properties can be set within an `AtlasSystem`'s constructor once to initialize the system for the type of updates it will do during its lifecycle in an `IEngine`.

## Setup
`AtlasSystem` provides `protected` methods for setting up and customizing how a `ISystem` updates its `IFamilies`.
* `AddingEngine(IEngine engine)`
  * Used to call `engine.AddFamily<T>()` to add `IFamilies` to the `IEngine` and system.
  * Perform any additional `IEngine`-dependent setup work.
* `RemovingEngine(IEngine engine)`
  * Used to call `engine.RemoveFamily<T>()` to remove `IFamilies` from the `IEngine`.
  * Perform any additional `IEngine`-dependent cleanup work.
* `SystemUpdate(float deltaTime)`
  * The update loop for all systems.
  * Update your system's `IFamilies` and perform time-dependent operations.