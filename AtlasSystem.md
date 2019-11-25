## What are Systems?
In Atlas, systems are logic classes that provide an update loop to `IFamilies` for an aspect of your game. All user-defined/sub-classed systems are derived from an abstract `AtlasSystem` class, which implements the `ISystem` interface. `ISystem` provides properties and methods for:
#### Priority
The priority of the system relative to other systems in the `IEngine`. Systems are sorted in a predictable, sequential order by priority from lowest-to-highest value.
#### TimeStep
Determines if a system is fixed-time, variable-time, or event-driven. This changes how/if `SystemUpdate(float deltaTime)` is called.
* Fixed-Time: `deltaTime` is set to `IEngine.DeltaFixedTime`. `SystemUpdate()` may be called multiple times during an `IEngine` update cycle.
* Variable-Time: `deltaTime` is set to the time between `IEngine` updates. `SystemUpdate()` is called once during an `IEngine` update cycle.
* None: `SystemUpdate()` is ignored. System logic is called based on events/messages.
#### DeltaIntervalTime
The amount of time that should elapse before updating the system. This is useful for systems that only need intermittent updates.

## Setup
Most properties can be set within an `AtlasSystem`'s constructor once to initialize the system for the type of updates it will do during its lifecycle in an `IEngine`. `AtlasSystem` also provides `protected` methods for setting up and customizing how a `ISystem` updates its `IFamilies`.
* `AddingEngine(IEngine engine)`
  * Used to call `engine.AddFamily<T>()` to add `IFamilies` to the `IEngine` and system.
  * Perform any additional `IEngine`-dependent setup work.
* `RemovingEngine(IEngine engine)`
  * Used to call `engine.RemoveFamily<T>()` to remove `IFamilies` from the `IEngine`.
  * Perform any additional `IEngine`-dependent cleanup work.
* `SystemUpdate(float deltaTime)`
  * The update loop for all systems.
  * Update your system's `IFamilies` and perform time-dependent operations.