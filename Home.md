> Beware! Work in progress.

Hypebus allows developers to add other adapters for different APIs other than using the default CUMTD API. This documentation attempts to describe the standard interfaces that will be used.

##Adapter
An adapter is an Angular service that has the following interface. All methods are expected to return an Angular promise `$q.promise`.

| Method                  | Return value in Promise     | Description 
| ----------------------- | --------------------------- | ----------------
| `getAllStops`           | array of `StopLiteral`      | Returns a list of all stops available
| `getBusInformation`     | `BusLiteral`                | Returns an object representing a bus
| `getDefaultMapSettings` | `MapSettingsLiteral`        | Returns an object describing the default map settings
| `getNearbyStops`        | array of `StopId`           | Returns a list of stop id's of stops near a location
| `getUpcomingDepartures` | array of `DepartureLiteral` | Returns a list of upcoming departures of a stop
| `searchStops`           | array of `StopId`           | Returns a list of stop id's that best match an input string


##Definitions

###Bus
Inherits `Observable`.

| Property    | Type              | Description
| ----------- | ----------------- | ---------------
| id          | string            | Bus id
| headsign    | string            | Bus description. Usually the text on a bus headsign.
| location    | `LocationLiteral` | Lasted updated location for a bus.
| origin      | `Stop`            | The origin stop for a bus on a route.
| destination | `Stop`            | The destination stop for a bus on a route.