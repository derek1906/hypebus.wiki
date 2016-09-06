A singleton from the `Transit` service that communicates with the provided adapter.

##Properties
None

##Methods
None

##Static Methods

###`.getAllStops()`
Gets every stop. This method will cache the data retrieved such that every future calls to this method will return the same `StopsSet` object.

Returns: _`Promise`_ A [[StopsSet]].

###`.getBusInformation(String busId)`
Gets information of a bus with `busId` as `id`.

Returns: _`Promise`_ A [[Bus]]. The promise will reject if a bus with such id cannot be found.

###`.getDefaultMapSettings()`
Get default map settings from the adapter.

Returns: [[MapSettingsLiteral]]

###`.getNearbyStops()`
Get an array of stops that are near the user. Requires Geolocation API.

Returns: _`Promise`_ An array of [[StopId]].

###`.searchStops(String input)`
Get an array of stops that match the input string.

Returns: _`Promise`_ An array of [[StopId]].