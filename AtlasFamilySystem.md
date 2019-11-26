## What are Family Systems?
`AtlasFamilySystems` are logic classes that provide an update loop to one family for an aspect of your game. All user-defined/sub-classed systems that process one family can be derived from this abstract class, which implements the `IFamilySystem` interface. `AtlasFamilySystem` handles a lot of the boilerplate code that would go into setting up and updating a family with no other family dependencies.

## Properties
#### `Family`
The family of entities that your system will process. This property is automatically set once your system is added to the engine.
#### `Update Sleeping Entities`
Determines if your system updates sleeping entities during update cycles.
* `True`: All entities/members of the family are updated.
* `False`: All non-sleeping entities/members of the family are updated.

## Methods
`AtlasFamilySystem` provides protected methods you should override for setting up and customizing how your system updates its family members.
#### `MemberAdded(IFamily<TFamilyMember> family, TFamilyMember member)`
* Called when a family member is added to the family.
* Perform any family member setup work.
#### `MemberRemoved(IFamily<TFamilyMember> family, TFamilyMember member)`
* Called when a family member is removed from the family.
* Perform any family member cleanup work.
#### `MemberUpdate(float deltaTime, TFamilyMember member)`
* Called when a family member is being updated.
* Perform any time-dependent family member work.
