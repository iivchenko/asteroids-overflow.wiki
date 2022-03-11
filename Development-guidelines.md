## Philosophy

* Meta framework or high level framework
* Abstract from the low level libraries (graphics, sound, input etc.)
* 100% Modular and abstract (SOLID) so the end developer can assemble own framework
* .NET based
* Rely on .NET features more than own build (like Vector2)
* Try to avoid using libraries in the engine as the engine will migrate to other languages eventually

## Architecture
### Entities
* Represent game objects/actors e.g. asteroid, ship, UFO, projectile etc.
* Internal state of an entity should be managed by the entity
* Interaction with other entities should be managed by systems or rules
* External stuff should be managed by Rules

### Systems
* External logic to manage entities, its interaction, game play

### Game Rules
* Represented as a system 
* Different kind of messages, events should be managed by rules e.g. collisions, etc.