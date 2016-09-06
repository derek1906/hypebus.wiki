Describes a stop.

##Properties
| Property    | Type              | Description
| ----------- | ----------------- | ---------------
| id          | `StopId`          | Stop id
| rootId      | string            | Top most stop id
| name        | `string`          | Stop name
| fullname    | `string`          | Full stop name
| location    | `LocationLiteral` | Location of the stop
| substops    | `StopsSet`        | A list of substops inside a stop

##Methods

###`.getUpcomingDepartures()`
Get a list of upcoming departures for a given stop.

Returns: `_Promise_` An array of `Departure`.