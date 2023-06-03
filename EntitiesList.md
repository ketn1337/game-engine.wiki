# Overview
Describes the list of entities.
# Constructor
* `EntitiesList(List<Entity> entities)`
> Generetes the list of given entities.
# Properties
* `this[Identifier identifiers]`
> Returns the method `Get(identifiers)`
# Methods
* `Append(Entity entity)`
> Add the given entity in the list.
* `Remove(Entity entity)`
> Remove the given entity from the list.
* `Get(Identifier identifiers)`
> Returns the entity with given ID.
* `Exec(Action<Entity> func)`
> Applies the given function for all entities in the list.
