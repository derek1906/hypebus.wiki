Describes a stop.

##Properties
| Property    | Type                | Description
| ----------- | ------------------- | ---------------
| id          | [[StopId]]          | Stop id
| rootId      | string              | Top most stop id
| name        | string              | Stop name
| fullname    | string              | Full stop name
| location    | [[LocationLiteral]] | Location of the stop
| substops    | [[StopsSet]]        | A list of substops inside a stop

##Methods

###`.getUpcomingDepartures()`
Get a list of upcoming departures for a given stop.

Returns: _`Promise`_ An array of [[Departure]].

##Static methods

###`Stop.toStop(Object obj)`
Transform a potential [[StopLiteral]] to a [[Stop]].

Returns: `null` if `obj` is "falsy", and [[Stop]] if `obj` is a [[StopLiteral]]. Undefined behavior if `obj` is none of those.