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

###`.getConfig()`
Get adapter configurations including default map settings and data provider information.

Returns: [[TransitAdapterConfigLiteral]]

###`.getNearbyStops()`
Get an array of stops that are near the user. Requires Geolocation API.

Returns: _`Promise`_ An array of [[Stop]].

###`.getStop(String stopId, Boolean allMatches)`
Shortcut for getting all stops then picking the matched stop from the [[StopsSet]]. If stop with `stopId` cannot be found then the returned promise rejects.

Returns: _`Promise`_ If `allMatches` is true then it will recursively search through the set and returns an array of [[Stop]], otherwise it returns a [[Stop]].

###`.searchStops(String input)`
Get an array of stops that match the input string.

Returns: _`Promise`_ An array of [[Stop]].