# Overview
Describes an entity in the game.
# Constructor
* `Entity(CoordinateSystem cs)`
> Generates a dictionary(string, object) which describes the entity in the coordinate system `cs` and with unique ID.
# Properties
* `Id`
> Returns ID of the entity.
* `CS`
> Returns the coordinate system in which the entity resides.
* `this[string prop]`
> Get: returns the method `GetProperty(prop)`.
> Set: calls the method `SetProperty(prop, value)`.
# Methods
* `SetProperty(string prop, object value)`
> Set a property in dictionary with key `prop` and value `value`.
* `GetProperty(string prop)`
> Returns value in dictionary with key `prop`.
* `RemoveProp(string prop)`
> Remove property in dictionary with key `prop`.