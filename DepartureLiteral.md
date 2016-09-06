A literal representation of `Departure`.

##Properties
| Property        | Type            | Description
| --------------- | --------------- | ---------------
| attributes      | keyValuePair    | Describes special attributes for the stop
| bus             | [[BusLiteral]]  | Bus that will be departing
| expectedMinutes | Number          | Expected remaining time in minutes
| expectedTime    | string          | Expected departure time in ISO 8601
| origin          | [[StopLiteral]] | The origin stop for the departure.
| destination     | [[StopLiteral]] | The destination stop for the departure.
| routeId         | String          | The route id for the departure

##Methods
N/A