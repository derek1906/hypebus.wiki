Describe a departure event in the future.

## Properties
| Property        | Type          | Description
| --------------- | ------------- | ---------------
| stopId          | [[StopId]]    | Stop that this departure is for
| attributes      | keyValuePairs | Describes special attributes for the stop
| bus             | [[Bus]]       | Bus that will be departing
| expectedMinutes | Number        | Expected remaining time in minutes
| expectedTime    | String        | Expected departure time in ISO 8601
| origin          | [[Stop]]      | The origin stop for the departure.
| destination     | [[Stop]]      | The destination stop for the departure.
| routeId         | String        | The route id for the departure

## Methods
None