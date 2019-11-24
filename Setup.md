## Basic Setup
Basic setup can be done in 2 simple lines.
```
var root = new AtlasEntity(true);
var engine = root.AddComponent<IEngine, AtlasEngine>(new AtlasEngine());
```
* `var root = new AtlasEntity(true);` creates an `IEntity` that will be the root of the scenegraph. A constructor value of `true` creates a root `IEntity`.
* `var engine = root.AddComponent<IEngine, AtlasEngine>(new AtlasEngine());` adds an `IEngine` component to the root `IEntity`.
* Since all `IComponents` listen for `IEntities` managing them - and `IEngines` are `IComponents` - the `IEngine` automatically adds the root `IEntity` to its managed `IEntities`. The `IEngine` then listens for any scenegraph changes and adds/removes `IEntities` automatically.

## Advanced Setup
Out of the box, the `AtlasEngine` class provides very basic `ISystem`/`IFamily` instantiation.
* Systems
  * `protected virtual ISystem CreateSystem(Type type)`
  * Instantiates an `ISystem` from the given `Type`.
* Families
  * `protected virtual IFamily<TFamilyMember> CreateFamily<TFamilyMember>()`
  * Instantiates an `IFamily<TFamilyMember>` from the given `TFamilyMember` `Type`.

It is highly recommended that `AtlasEngine` be sub-classed to have `protected virtual ISystem CreateSystem(Type type)` overridden to provide more robust support for `ISystem` key/value pairing. This will allow your game to request an `ISystem`, to which your sub-classed `AtlasEngine` can then provide an interface-to-class mapping and provide custom implementations.