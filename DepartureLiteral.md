A literal representation of `Departure`.

## Properties
| Property        | Type            | Description
| --------------- | --------------- | ---------------
| stopId          | [[StopId]]      | Stop that this departure is for
| attributes      | keyValuePair    | Describes special attributes for the stop
| bus             | [[BusLiteral]]  | Bus that will be departing
| expectedMinutes | Number          | Expected remaining time in minutes
| expectedTime    | string          | Expected departure time in ISO 8601
| origin          | [[StopId]]      | The origin stop id for the departure.
| destination     | [[StopId]]      | The destination stop id for the departure.
| routeId         | String          | The route id for the departure

## Methods
N/A