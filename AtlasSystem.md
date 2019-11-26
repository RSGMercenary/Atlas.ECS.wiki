## What are Systems?
`AtlasSystems` are logic classes that provide an update loop to families for an aspect of your game. All user-defined/sub-classed systems are derived from this abstract class, which implements the `ISystem` interface. Most properties can be set within your systems's constructor to initialize it for the type of updates it will do during its lifecycle in the engine. 

## Properties
#### `Priority`
The priority of the system relative to other systems in the engine. Systems in the engine are sorted in a predictable, sequential order by priority from lowest-to-highest value. This may be set in the constructor, but can also be set elsewhere if you decide to provide more complex system instantiation in your engine.
#### `Time Step`
Determines if a system is fixed-time, variable-time, or event-driven. This changes how/if `SystemUpdate(float deltaTime)` is called.
* Fixed:
  * `deltaTime` is set to the engine's `DeltaFixedTime` value.
  * `SystemUpdate()` may be called multiple times during an engine update cycle.
* Variable:
  * `deltaTime` is set to the engine's `DeltaVariableTime` value.
  * `SystemUpdate()` is called once during an engine update cycle.
* None:
  * `SystemUpdate()` is ignored.
  * System logic is called based on events/messages.
#### `Delta Interval Time`
The amount of time that should elapse before updating the system. This is useful for systems that only need intermittent updates.

## Methods
`AtlasSystem` provides protected methods for setting up and customizing how your system updates its families and members.
#### `AddingEngine(IEngine engine)`
* Used to call `engine.AddFamily<T>()` to add families to the engine and system.
* Perform any additional engine-dependent setup work.
#### `RemovingEngine(IEngine engine)`
* Used to call `engine.RemoveFamily<T>()` to remove families from the engine.
* Perform any additional engine-dependent cleanup work.
#### `SystemUpdate(float deltaTime)`
* The update loop for systems.
* Perform any time-dependent work.