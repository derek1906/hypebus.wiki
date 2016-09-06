A container for multiple stops.

##Properties
| Property    | Type              | Description
| ----------- | ----------------- | ---------------
| stops       | keyValuePairs     | [[Stops|Stop]] that are contained inside this set.

##Methods

###`.add(StopLiteral stop)`
Add a stop to the set.

Returns: none

###`.getList()`
Generate a list of all directly contained stops within the set.

Returns: Array of [[Stop]]

###`.getRecursiveList()`
Generate a list of all contained stops within the set.

Returns: Array of [[Stop]]

###`.getStop(String id, [Number level])`
Get a stop with id `id`. `level` is intended to be used internally only.

Returns: `null` if no stop with id `id`, [[Stop]] if found.

###`.remove(Stop stop)`
Remove `stop` from the set.

Returns: none