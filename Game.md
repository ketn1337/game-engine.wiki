# Overview
The game class describes the base object of the game being created.
# Constructor
* `Game(CoordinateSystem cs, EntitiesList entities)`
> Generates the game object with the coordinate system `cs` and the entities list `entities`.
# Properties
* `CS`
> Returns the coordinate system in the game.
# Methods
* `Run()`
> Executes the game launch script.
* `Update()`
> Executes the gameplay "update" script.
* `Exit()`
> Executes the "exit" script from the game process.
* `Append(Entity entity)`
> Added the given entity in the entities list.
* `Remove(Identifier idSet)`
> Remove the entity with given ID from the entities list.